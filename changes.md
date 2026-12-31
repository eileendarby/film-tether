# Changes

A dated log of code changes made to Film Tether. Newest first.

## 2026-12-31 — Quiet the Swift 6.4 warnings

The rebuilt Mac compiles with Swift 6.4, whose new diagnostics flagged four
spots. None changed behaviour:

- `Sources/Archive/NumberRange.swift` — an unused `first` binding in the
  suffix-run pattern is now `_`.
- `Sources/App/MenuBarTidy.swift` — the sidebar selector is written with
  `#selector(NSSplitViewController.toggleSidebar(_:))` rather than built
  from a string, so the compiler checks it.
- `Sources/App/ArchiveModel.swift` — the engine-listener task captures
  `self` weakly at the outer closure, where the note asked for it, instead
  of only in the inner one; and the render-polling task, which already runs
  on the main actor, no longer `await`s the model's own properties.

The release build is warning-free again apart from the linker's note that
brew's libgphoto2 targets a newer macOS than the app, which is expected.

## 2026-10-09 — The Makefile asks SwiftPM where the build went

After the Xcode update, Swift 6.4's SwiftPM writes products to
`.build/out/Products/<Config>`; the Makefile still read them from
`.build/<arch>-apple-macosx/<config>`, a tree last written in September, so
every bundle since re-signed that stale binary and reported OK while the
tests — which compile for themselves — passed on the new code. `BUILD_DIR`
now comes from `swift build --show-bin-path`.

## 2026-10-09 — Show notes are threads; the public note is the caption

The archive changed its show endpoints: `notes.private` and `notes.qc` are
arrays of `{ id, note, author, created }` rather than strings (always
present, oldest first, `created` null on migrated notes — undated is the
fact), and `notes.public` is gone, replaced by `caption` at the top level —
the show's published description. A show lookup was failing to decode on
the first. The model follows the new shape, the show card reads `caption`
(its [bracketed] phrases still search), and nothing changes in what is
sent: Film Tether never wrote notes, and `createShow` sends only category,
number and name.

## 2026-09-26 — Auto-crop never ends in a dead end

When the detector finds no negative it used to stop with "set the crop by
hand" — and there was no such thing to do. Now it puts a 100 × 100 pixel
box in the centre of the frame, in editing, and says so; the operator drags
it out to the negative from there. Its source is recorded as manual.

## 2026-09-26 — Overwrite clears the picture at once; the raw scan shows on landing

Rescanning with Overwrite still left the earlier picture in the Scanned
list. The three moments are now explicit and independent of the send:
choosing Overwrite clears the picture held for that name there and then,
before the shutter; the new file is rendered and shown the moment the
capture lands — the raw scan, before the send has started; and the
archive's derivative replaces it, fetched past the cache, once rendered.

## 2026-09-21 — A rescan shows the rescan

Scanning a frame again in the same session, with Overwrite, left the first
scan's picture in the Scanned list. The picture is dropped only if the
archive's asset list already showed the frame as filed, or if the picture
was the archive's — and after a first scan earlier in the session it was
the local rendering of the first file, with the list not yet re-read; so
nothing was dropped, the new file was never rendered (that only happened
when no picture existed) and the later upgrade skipped it. Now a new
capture for an asset always drops the picture held, the new file is always
rendered when its send is filed, every rendered send refreshes its picture,
and the archive's thumbnail is always fetched past the local cache.

## 2026-09-19 — Inventory categories roll up

Each category in the inventory has a caret: click it to roll the category
up, so the rows you're working through stay in view. A rolled-up category
shows its row count. The state is remembered per category; Envelopes and
Onion Skins start rolled up.

## 2026-09-18 — Which scanner this is

A new *Scanner* section under *Archive API*: the machines the archive knows
(`GET /v1/scanners`), fetched at startup and after sign-in, in a picker —
the row flagged `unknown` left out, since the archive refuses it as it
refuses none at all — the heading wears the red star of a required field.
The choice is remembered by the archive's id, dropped
if the archive no longer offers it, and sent as `scanner` with every
transfer registration; a run can't start until one is chosen. A send that
was refused for naming no scanner goes again with the current choice on
*Retry*.

## 2026-09-15 — The preview flops before it turns, as the archive does

The preview mirrored after the quarter turn; the archive mirrors before it.
A mirror and a quarter turn don't commute — the two orders differ by a half
turn, and being about the centre is exactly what makes the difference that
clean — so with Emulsion Up and a turned preview, the picture on screen was
a half turn from the derivative. The archive demonstrated it on a marked
pixel; that demonstration is now a test. The preview now mirrors in sensor
space and then turns, every display↔sensor mapping follows suit, a crop box
on screen reflects top-to-bottom rather than left-to-right when the mirror
is toggled under a turned preview, and the rotate buttons turn the box the
same way whichever way the film lies.

## 2026-09-15 — Emulsion Up mirrors, as measured

With *Emulsion Up* ticked the preview was the wrong way round. On this rig a
negative lying emulsion-up comes off the sensor mirrored — the opposite of
what the theory said — so the mirror now applies while the box is ticked,
and each scan goes up with `flop: true`; unticked, for a strip lying
emulsion-down, nothing is mirrored and `flop` is false. The checkbox keeps
its meaning and its default; only what it does changed.

## 2026-09-15 — The toolbar is laid out by arithmetic, not by trial

The layout sequence was chosen by handing `ViewThatFits` every candidate —
two dozen whole toolbars, menus and all — and it measured them on every
layout pass, which with live view running is every frame. The app crawled
and resizing stuttered. Now seventeen hidden pieces (the fixed part, each
toggle labelled, each as an icon) are measured once, `ToolbarLayout` picks
the widest layout that fits by adding them up, and one bar is rendered. The
sequence is unchanged and now has tests.

## 2026-09-15 — Live view starts itself

When a camera connects, live view is started without being asked, after the
clock sync so the two writes don't race for the USB pipe. If it fails the
Live button is there to try again.

## 2026-09-15 — Toolbar layouts, in order

The bar stayed icons-only however wide the window: its `ViewThatFits` sat
beside a `Spacer` in an `HStack`, which offered it half the width; it now has
layout priority and is offered all of it. And the bar now has a defined
sequence of layouts, widest first, the first that fits being shown:

1. One row, every toggle labelled; then labels go from the right — Archive
   first, then Box, Peaking, Crop, Auto-Crop… — until all eight toggles are
   icons.
2. A second row. Buttons drop to it from the right, one at a time — the
   toggles first, Archive then Box…, then Rotate, Zoom, Live and Capture —
   and a button on the second row is labelled.
3. With everything on the second row, its toggles go compact from the left
   until all are icons. That is the window's minimum width: the wider of
   the pickers row and the second row.

Capture, Live, Zoom and Rotate drop to the second row too because the
sequence needs the second row to be the wider one for step 3 to mean
anything; with them on the first row it never was.

Capture, live view, zoom and rotation keep their text throughout. The
manual-focus stepper never unfolds: it is two lines tall and read as the bar
growing a row, so it stays a menu; the keys are the same.

## 2026-09-15 — The archive as the destination

Signed in, the status bar's *Destination* is the Archive API address, with
the name the next capture will be filed under when a row is hot; clicking it
opens the tray. While the archive is the destination — signed in, a row hot
— captures are written to a cache folder (`~/Library/Caches/Film Tether/
Uploads`) rather than the capture folder, and each file is removed once its
send is filed, its thumbnail having been made first if the Scanned list
still needs one. Files in the operator's own folder are never touched.

## 2026-09-15 — Control over overwrites: versions on the hot row

In the Scanning panel the name the next capture will be filed under turns
**red** when the archive already holds a scan under it — sending would
overwrite — and − / + beside it step the version number (00, 01, 02…) until
it isn't. Capture itself asks before overwriting: when the name is taken, a
sheet offers Cancel (the default, so the capture key can't answer it), New
Version (steps past the taken name and captures) or Overwrite. On an
overwrite the picture held for that asset is dropped, and once the archive
has rendered the replacement it is fetched past the day-long cache the
derivatives are served with, so the Scanned list shows the new scan rather
than the old. The chosen
version is sticky across frames; the RAW goes to it and
a JPEG alongside to the version after. The name shown is made from the
version-00 id for display and the check only; the id that is sent always
comes from the server (registered at that version, or named in its 409) and
is remembered on the row. The overwrite check reads every version of the
show's assets; the inventory colours still count canonical versions only.

## 2026-09-15 — The status bar names the camera

After the connection badge, the body's own name as it reports it — "Canon
EOS R5m2" — with the lens in the tooltip. A day spent calling the camera an
R5 when the file and the body both said R5 Mark II is the reason.

## 2026-09-15 — The film block says negative or positive

`film` now carries `negative` alongside `monochrome`: true when the preview
is inverted, which is exactly when the operator is looking at a negative;
false for a positive — a slide, a print, a contact sheet. The archive needs
both to build the derivatives the right way round and in the right colour.

## 2026-09-15 — The crop says what raster it was measured against

A derivative came back with white above the picture and black to its right,
from a crop that cut the CR3 exactly right here. The archive decodes the R5
file to its full 8480×5650 sensor readout, masked border included; ImageIO,
Canon's software and libraw's default all deliver the nominal 8192×5464
image, which sits at an offset inside that. The fractions were of the
nominal image and were applied to the readout.

`crop` now carries `reference: { width, height }` — the raster the box and
the fractions are relative to — so the server can check its decode against
it and decode to the same raster, or map through the sensor margins, rather
than apply fractions to whatever it happened to get.

## 2026-09-15 — The footer's crop numbers are the file's

With the preview turned 90°, the footer read the crop box in display space
multiplied by the file size — axes swapped, so a box that was sent (rightly)
as `1562,29 → 7238,5448` read `38,1042 → 8171,4828`. The footer, the
applied-crop notice and the film-size check after auto-crop now all go
through the same un-turning as the payload, so what the footer says is
what the archive gets.

## 2026-09-15 — One refresh per burst of camera events

The previous change refreshed the settings on every property event the body
sent that it could not name. In live view the body sends plenty — focus,
battery, metering chatter — and a config read per event starved the frame
stream and left live view unable to start: "libgphoto2 error -110: I/O in
progress". Event-driven refreshes are now coalesced: one for a burst, never
more than one in flight, at most every three seconds. A dial change still
reaches the toolbar; it just arrives a moment later, in one read.

## 2026-09-15 — The toolbar tells the truth about the body's dials

A scan made with the body set to RAW went up with `image_format: "RAW + L"`,
and the toolbar was showing the same. The body announces every setting
change as a property event, and the event drain applied three of them —
shutter, ISO, aperture — and dropped the rest. There is no periodic refresh
during live view (deliberately: a config read costs USB time the frame
stream needs), so a format changed on the body's own dial stayed wrong in
the interface until the next capture, and went to the archive wrong with it.

The drain now applies every event it can name — image format, white
balance, colour temperature, metering mode, exposure mode — refreshes on a
lens change, and for any name it doesn't know does a full refresh rather
than assuming it doesn't matter. Two more changes on the payload side:

- The hook now runs after the post-capture refresh, so the camera values are
  what the body reports now.
- The `camera` block carries the values as the body reports them — `100`,
  `8`, `1/125` — read after the capture, and the image format is checked
  against the files the capture produced: a RAW alone under a
  label that promises a JPEG is reported as `RAW`, and the reverse as
  `RAW + JPEG`. The files are what was scanned; they win.

## 2026-09-14 — Capture attributes go with the scan

The archive now takes what the operator did to a frame along with the scan
(`POST /v1/uploads` with an `attributes` object) and applies it when it
builds derivatives, so every thumbnail and gallery image is the photograph
rather than the whole scan with its rebate. Each capture now sends:

- `rotate` (0/90/180/270) and `flop` — from a new *Emulsion Up* checkbox in
  the Scanning panel, ticked by default. Unticked, the live preview is
  mirrored (after the quarter turn, before straightening) so the operator
  sees the picture the right way round, every display↔sensor mapping — the
  crop box, the metering box, the eyedropper — goes through the mirror too,
  a crop box on screen is reflected when the setting changes so it stays on
  the same film, and each scan is sent with `flop`. `PreviewOrientation` in
  the Scan library carries the turn and the mirror together, with tests;
- the crop box is inset on every side by ceil(halfwidth × sin θ) pixels
  before it is sent when straightening is in force, so the straightened cut
  can't reach the wedge of nothing the turn leaves at the picture's edge —
  the archive copes with such a box, but the scanner shouldn't send one;
- `crop`: the box in the file's own pixels and as fractions, `straighten`
  (the fine angle), the film size, and how the box came to be (`auto`,
  `manual`, `previous`);
- `white_balance`: the Kelvin sent to the camera, the host-side R/G/B gains,
  and where the film base was clicked, in file pixels;
- `film.monochrome`, `camera` (body and lens read from the camera, plus
  ISO, shutter, aperture and image format) and `software`.

One correction on the way out: on screen the picture is straightened about
the frame's centre and the box drawn square over it, while the archive
straightens about the box's centre. Same angle, different pivot, so the
box's centre is moved to where it lies in the unstraightened file. A dozen
pixels for a box far from the middle at a third of a degree — a visible
sliver of rebate if ignored.

Attributes are checked before a transfer is registered and a refusal is a
422 for the whole send, so anything the archive would refuse is put right
here: an odd rotation becomes 0, straightening is held to ±45°, a box that
runs a pixel off the edge is pulled back inside, and the crop's format is
pinned to the row's. `CaptureAttributes` lives in the Archive library with
tests for the wire shape (snake_case), the round trip, and the validation.

## 2026-09-14 — Space in a text field is a space

The capture hotkey (Space by default) was taken by the app-wide key monitor
before any text field saw it, so "New York" could not be typed into the show
search. The monitor now leaves the key alone while a text field is being
edited, as it already did for the focus-stepping keys.

## 2026-09-14 — A toolbar that fits a laptop

With the archive tray open the window could not be narrower than 1850 pt,
wider than a 16″ MacBook Pro. Two changes to the toolbar:

- The manual-focus stepper (six step buttons and the position counter, two
  rows of small controls) folds into one **Focus** menu in the icons-only bar.
  On a copy stand focus is set once and left, and the keys — `,` and `.`,
  with Option for medium and Control for coarse steps — work regardless.
- A third layout for windows too narrow even for the icons-only bar: the
  pickers on one row, the buttons on a second. `ViewThatFits` picks it when
  the single row would clip, and the window minimum is measured from it.

Measured minimum content width with the tray open: 1850 → 1670 with the
focus menu alone → **1057** with the stacked bar (696 for the bar itself).

## 2026-09-14 — The archive tray: file scans straight into the database

The right-hand side of the window is now a tray that talks to the Eileen Darby
Images REST API (v1), so a strip of negatives is catalogued and uploaded as it
is scanned — nothing renamed afterwards, nothing sent in a second pass. It
fills the full height beside the preview and is put away with the toolbar
button or View → Hide Archive Tray (Cmd-Shift-T). The split between it and
the camera can be dragged (300–720 pt, 400 by default) and the width is
remembered.

**Scan tab**, four sections in a fixed order, which is also the order of
the work. Add Assets and Scanning replace each other in the fourth slot.

- **Archive API.** A green dot when this device is connected. The API address, login, password and a device name. The server
  emails a one-time code; that is typed once per device, never again. The
  refresh token is kept in `~/Library/Application Support/Film Tether/` as a
  0600 file (not the keychain: the app is ad-hoc signed, and every rebuild
  would prompt). The password is never stored. A `401` refreshes the token and
  retries once; a refused refresh signs the device out and says so.
- **Active Show.** One field, "Search or Create a show": a show code in any
  loose form is expanded (`T316` → `T00316`) and matched exactly; anything
  else is searched across every field, notes included, so "Cole" finds every
  show with Cole in its name or notes, sorted by show code. Nothing found offers *Create Show*, and a result
  list ends with an *Add New…* link for the same purpose, since shows share
  names ("Kiss Me, Kate" exists several times under different codes). Either way:
  the typed text becomes the name (or the code, if it was one), a code is
  typed, and *Finish* makes the show with an empty inventory and makes it
  active.
  The chosen show's name and code are set half again as large as the rest
  of the panel. Its notes are shown with each [bracketed] phrase — the
  archive's cross-reference notation — as a link that searches for it. *Change* is always available: it finishes any row being scanned and
  brings the search back with the cursor in it.
- **Show Inventory.** What the show holds, by type, roll and range — "No
  assets in inventory" for a new show. The numbers are coloured by what the
  archive has: green when every frame has a scan filed, red when none has,
  yellow in between (read from each asset's `image` block, refreshed when a
  send completes); the tooltip gives the count. Clicking a row makes it hot: captures
  go to it from its first frame; clicking the hot row again finishes with
  it, as *Finish* does. (Everything in it is registered already, so
  nothing is created.)
- **Add Assets.** Type (from the server's type table), format (the film
  sizes by their database ids, 120mm Rollei by default), roll letter, first and last number. *Add
  Assets* registers them and they appear in the inventory above — only
  that; clicking the row is what starts scanning it. If some of a run is already
  registered the existing assets are adopted and only the gaps are
  registered, one by one. Asset ids are never composed here: every frame
  gets the id the server hands back.
- **Scanning.** Replaces Add Assets while a row is hot. Under the row's
  summary, what the archive already holds for it ("In archive: 1-4, 7 (5 of
  20)"), and *Next* starts at the first frame the archive lacks. The next
  frame, large, with its asset id; *Remove* for a negative that doesn't
  exist (the strip was miscounted): the asset leaves the row, and the
  archive too where the station may delete — a 403 is explained, not hidden.
  It asks first — the original and every derivative are deleted, and it
  cannot be undone — with Cancel the default;
  a bar down the left in the capture button's blue on a lighter tinted ground,
  so the row every capture is going to is the one thing in the tray that
  isn't grey. The inventory row it belongs to wears the same bar and tint;
  *Skip* for a frame that isn't there; *Back* to redo one; a field to jump to
  a frame; *Finish*, which is "done with this row for now" — the row stays
  in the inventory and can be made hot again — and brings Add Assets back.
  Every capture while a row is hot goes to the current frame and the position
  advances, so the loop is move the film, press capture.
- **Scanned.** Under Scanning, first the scanned inventory — "1-20, 26-35,
  55" — each block a link that jumps the list to its first frame; then the
  row's scanned frames in row order, each the width of the panel, captioned
  with its number while the picture is a local rendering and with the
  archive's filename once the archive's own derivative has taken over. Lazy: a picture is
  fetched when its cell scrolls into view, so a 500-frame row costs nothing
  until it's looked at. Made on this machine
  from the local file (QuickLook, so CR3 and JPEG alike) until the archive
  has rendered its own thumbnail, which then takes over — a row made hot
  later shows the archive's pictures for what it already holds.

Section headings are prominent, and every field and button has a tooltip.

**Queue tab:** every send with its progress, state (waiting, reading, sending
n/m blocks, sent, filed once the derivatives exist, failed with why), retry and
remove. Sends go one at a time in order. A transfer is registered first with a
SHA-256 per block and for the whole file, hashed in one pass; a damaged block
is re-sent on its own; an interrupted transfer resumes from what the server
says is outstanding. "Sent" is not "filed": derivatives are built by a cron
job afterwards, so the queue polls `rendered` every 15 s while anything is
sent-but-not-filed.

The show, the hot row with its position, and the queue survive a relaunch. A
new `Archive` library holds the client, models, parsing, hashing and upload
engine — Foundation and CryptoKit only, with 40 tests against a stubbed URL
session (refresh-on-401, the 409 already-registered path, resume, damaged
blocks, the signed-out pause).

Runs step by position, not number, so a suffix run (`12A-12C`) steps A → B → C
exactly as `1-120` steps; the jump field takes a number, a padded number, a
suffixed label, or a bare letter in a suffix run. A RAW+JPEG capture sends
both: the RAW to the asset's `00` version and the JPEG to a `01` version,
registered the first time that frame produces one (a redo reuses it).

Not yet: crop geometry, white balance and rotation can't be sent — the API has
no attribute writes.

## 2026-09-13 — Click the last capture to see it in Finder

The "Last: IMG_….CR3" readout in the footer is now a link: clicking it opens a
Finder window on the capture folder with that file selected. The model keeps
the URL of the last primary file alongside its name for this.

## 2026-09-13 — Settings → Camera: the drift readout climbed forever and the sync looked dead

The "Drift vs host" figure in Settings → Camera went red and grew by a second
every second, and "Sync camera clock to host now" appeared to do nothing about
it.

The readout subtracted the raw camera timestamp in the snapshot from a ticking
`Date()`. The ptp2 driver hands back the same connect-time reading for the
whole session, so that difference could only grow. The sync itself was fine —
it zeroes the stored camera-vs-host offset, which is what the footer clock
reads — but this tab never looked at the offset.

It now shows the camera clock reconstructed from the offset, ticking with the
host, and the drift is the offset itself: steady while the camera's clock is
steady, and zero after a sync. Same fix the footer got earlier.

## 2026-09-13 — The footer shows where the next capture will go

The right end of the status bar now shows the folder and filename the next
shutter press will produce, e.g. `Destination: /Users/alex/Pictures/Film Tether/IMG_20260913_142233_0004.CR3`,
with the time ticking so it reads as a prediction rather than a file that
exists. It is built by the same resolver capture uses, so it cannot drift from
what is written. The extension is taken from the last file the camera produced
this session; before any capture the `{ext}` token is shown as-is rather than
guessed. The sequence number is the one the next capture will actually get —
`CaptureResult` now reports the counter it consumed, and the model resets its
mirror whenever the capture object is rebuilt on reconnect, which is when the
counter itself starts over.

Clicking it opens Settings on the Capture tab, where both halves are changed.
The Settings window's TabView is now bound to a selection on the model so a
control elsewhere can pick the tab; SwiftUI's own remembered-tab index no
longer applies.

## 2026-09-13 — Remove the one-tab tab bar

The window opened with a tab bar across the top holding a single tab and a
"+" button to add more — for an app that has one window and can only ever
show one thing. It was also taking a strip of screen from the preview.

Tabbing was already being switched off (`NSWindow.allowsAutomaticWindowTabbing
= false`), but from `applicationDidFinishLaunching`, and by then SwiftUI had
already built the window. Whether a window can tab is decided when it is
created, and macOS remembers "show tab bar" per window in the app defaults, so
the window came up with the bar on every launch whatever was set afterwards.
That setting cleaned the View and Window menus, which is what it was measured
against, and never reached the window itself.

The switch now runs from `applicationWillFinishLaunching`, before the window
exists. The menu tidying is unchanged.

## 2026-08-01 — Fix a 16-second hang on the first click of the app menu

Clicking **Film Tether** in the menu bar froze the interface for about sixteen
seconds the first time, and left the menu's last item blank while it did.

`MenuBarTidy` walked the menu bar recursively. Reading `items` on a menu is what
makes the system populate it, and the **Services** submenu populates by asking
every application on the machine what it can do — so the tidy was triggering a
full Services enumeration on the main thread, every launch, to look for stray
separators in a menu it doesn't own.

Measured on the first click: **16.24 s** before, **0.22 s** after, with a second
click at 0.19 s.

Two changes, both narrowing what the tidy touches:

- It no longer recurses. Nothing it fixes is ever nested — the debris sits at
  the top level of each menu, and everything below that belongs to the system.
- The tracking notification fires for *every* menu, including each top-level
  menu as it opens and the toolbar's own pickers. It now acts only on the menu
  bar itself.

## 2026-08-01 — Live view reads as a lamp

The live-view button said "Live View ON" or "Live View OFF". It now shows a
small circle followed by "Live" — grey when the preview is stopped, green when
it's running.

The state is what you glance at between frames, and a colour reads faster than
a word does. It also fixes a smaller annoyance: the label used to change length
with the state, so the button resized and its neighbours shuffled every time
live view started or stopped. A fixed word and a lamp keep it still, and the
button is 48pt narrower than the longest of the two old labels.

Still the current state rather than the action, matching the other toggles in
that bar; the menu item stays phrased as a command, which is the macOS
convention for menus.

## 2026-07-31 — Apply the crop with Return, and a rotate button that lands square

**The crop overlay was blocking everything underneath it.** It covers the whole
pane — it has to, so the rotate handles can reach into the letterbox — which put
it between the operator and the eyedropper, the metering box and every other
tool while a crop was being adjusted.

Return now **applies** the crop: the values are recorded, the handles and the
dimming go, and the overlay stops taking the pointer. What's left is the box
drawn as a hairline **white rectangle with a black one just outside it**. Two
colours because one is never enough — a white line disappears into clear film
base and a black one into a dense frame, and a single negative routinely has
both within a few pixels of the crop's edge.

Disabling the gesture wasn't sufficient, incidentally: a `.gesture` that is
merely disabled still claims the pointer, so the layers underneath never see the
click. It has to be absent rather than inert.

**Two buttons instead of one.** **Auto-Crop** re-detects every time it's
pressed and holds no state, so pressing it again after nudging the box by hand
starts over. **Crop ON / Crop OFF** is greyed out until there's a crop and then
shows which mode it's in — labelled with the state it *is* in rather than the
one it would move to, matching every other toggle in that bar. Turning it off
fixes the box; turning it back on returns the handles.

Return does the same as turning it off. **Delete** clears the crop, but only
while it's being adjusted — a settled crop shouldn't be lost to a stray
keypress. Both are in the View menu alongside Auto-Crop.

**The rotate button lands on an exact quarter turn**, clearing any straightening
first. It's for getting the negative the right way up; carrying a fraction of a
degree through it means the button never reaches 0/90/180/270 again.

`AppModel.appliedCrop` holds the corners, the angle in force, and the pixel
rect, ready for the sidecar and the API. The status bar marks an applied crop
with a tick.

## 2026-07-31 — Auto-crop leaves a little slack

A detected crop sat exactly on the boundary the detector found, which is where
the picture stops — so it was liable to shave the outermost row off. Film isn't
always cut square enough for that last row to be worth defending, and a sliver of
rebate is easy to pull back in by hand while the reverse isn't.

Detected crops are now grown by **0.25% of their own size**, evenly on all
sides. On a 5300-pixel-wide 120 frame that's about 13 px overall, under 7 px a
side — in the 10–20 px range the breathing room was originally specified at.
Proportional to the box rather than the frame, so the slack is the same relative
amount whether the negative is 35mm or 8×10.

`CropBox.expanded(_:byFraction:)`, with 4 tests — that it grows on-centre, that
it's proportional to the box, and that it stops at the frame's edge.

## 2026-07-31 — Crop cursors, and straightening from the rotate handles

The crop box now tells you what a drag will do before you make it, and can
straighten the negative as well as frame it.

**Cursors.** Diagonal arrows on the corners, straight arrows on the edge
handles, and a rotate cursor in a band *just outside* each of the eight grips.
AppKit publishes neither a diagonal-resize nor a rotate cursor — Finder's are
private (`_windowResizeNorthWestSouthEast` and friends) — so these are drawn
from SF Symbols instead. Same shapes, they scale on a Retina display, and they
can't break on an OS update the way an undocumented selector can. Each is white
with a dark outline underneath, because the pointer sits over a negative that
may be any brightness and a single-colour cursor vanishes into half of them.

**Straightening.** Dragging a rotate zone turns the *picture* under a crop box
that stays square to the screen, which is how straightening works everywhere
else and the only arrangement where you can see whether a film edge has been
brought level. The angle is the sweep about the box's centre, measured from
where the drag began rather than accumulated per event, so clamping at the limit
doesn't make the picture drift.

The rotation button now reads the precise total — `268.5°` — and only shows a
decimal once there is one. Option-click clears the straightening.

**Two things kept deliberately separate.** The quarter turn and the fraction of
a degree on top of it are stored apart, because a quarter turn moves pixels to
new positions and loses nothing while any other angle has to resample. An
unstraightened preview never pays that cost. And the rotate band sits *outside*
the grips rather than inside, so resizing and straightening never compete for
the same pixel: aiming at the box resizes, aiming just past it straightens.

**The crop moved to display space.** Straightening turns the picture under the
box, and in sensor space that box is a rotated quadrilateral — the editor would
have to carry the angle through every grip. Storing what's on screen keeps the
editing arithmetic to rectangles. A quarter turn of the preview still carries
the box round with the film, and auto-crop now detects on the frame *as
displayed* so its result is already in that space.

**The overlay covers the whole pane, not just the picture.** The rotate handles
live in a band *outside* the box, so a crop taken right up to the edge of the
negative puts that band in the letterbox — and an overlay clipped to the picture
never receives the pointer there, so those handles don't exist. Found on a real
negative framed to the right-hand edge, where straightening from that side was
impossible. The overlay now works out where the picture sits inside the pane and
positions everything against that, leaving the band free to reach into the
letterbox. Since the straightening angle is a single value, one reachable rotate
zone anywhere around the box is enough.

**New:**

- `Sources/Scan/FineRotation.swift` — resampling rotation that keeps the
  source's dimensions, so the picture's corners rotate out of view rather than
  the frame growing to hold them. A canvas that grew with the angle would move
  the image under a box that is trying to stay still.
- `Sources/App/CropCursors.swift` — the cursors.
- 7 more tests in `CropBoxTests`, including that a point inside the box is never
  a rotate however close to an edge, and that the angle corrects for the pane's
  aspect — without that a straightening drag runs fast on one axis and slow on
  the other and stops tracking the pointer.

## 2026-07-31 — Auto-crop in the app: a Crop button and an adjustable box

The detector is wired in. **Crop** in the toolbar finds the negative under the
lens and puts an editable box on it; clicking again clears it. No five-second
still-frame trigger — a button is predictable, and detection that fires on its
own while you're still positioning film is worse than no detection.

The box has eight grips: four corners that move two sides each, four edge
midpoints that move one. Drag inside to slide it whole. Everything outside is
darkened so the crop reads at a glance, with thirds drawn inside it. The
corners appear in the status bar and follow the box as it moves — quoted in the
*captured file's* pixels once a capture has told us how big that is, and in the
preview's until then.

**Rotation is handled by converting, not by cases.** The crop is stored in
sensor space so turning the preview doesn't move it, and the editor works
entirely in the rotated space the operator is looking at, converting once on
each side of the edit. Otherwise every grip would need to know which side of the
sensor it currently corresponds to, and there are four rotations and eight grips.

**Session memory.** A confirmed detection sets the expected film format, which
persists across launches and is what the next negative's detection is checked
against. Only `.detected` teaches it — the fallback's shape comes *from* the
expectation, so learning from it would be circular.

**New:**

- `Sources/Scan/CropBox.swift` — hit-testing and drag arithmetic, plus
  `PreviewRotation.displayRect`/`sensorRect`. Kept out of the view because
  corner arithmetic is where crop editors go wrong in ways that are tedious to
  find by hand: a corner dragged past its opposite, a box collapsing to nothing
  and becoming impossible to grab again.
- `Tests/ScanTests/CropBoxTests.swift` — 16 tests, including that a side dragged
  past its opposite stops rather than inverting the rect, and that the rotation
  round trip is exact so the box can't creep each time the preview is turned.
- `Sources/App/CropOverlay.swift` — the overlay.

**Changed:**

- `Sources/App/AppModel.swift` — `cropRect` (sensor space), `runAutoCrop`,
  `clearCrop`, `cropPixelRect`, and the captured file's pixel size, read from
  its header rather than by decoding an 8000-pixel-wide RAW.
- `Sources/App/AppSettings.swift` — the expected format persists, stored by the
  catalogue's numeric id since that's the database's id and travels into the API
  unchanged; the name would break on a rename.
- `Sources/App/ExposureBar.swift`, `Sources/App/StatusFooter.swift`,
  `Sources/App/LiveViewPane.swift` — button, readout, overlay.

Available at Fit only. At 100% the pane shows a window onto part of the frame,
so a box drawn in pane coordinates wouldn't sit where it claims to — the same
reason the metering box and the eyedropper are disabled there.

## 2026-07-30 — Auto-crop, part 2: find the frame by walking out from under the lens

Replaces the strip detector from part 1. That one profiled the whole picture,
decided which way the film ran, then picked the frame containing the centre. On
the two real captures we have it got the axis wrong on one and reported six
inter-frame gaps on the other — which is a negative filling the entire frame
with no edges visible anywhere.

`FrameFinder` instead starts at the point under the lens and walks outwards
along each axis until it runs into unexposed film. The frame under the lens is
then correct by construction rather than chosen afterwards, and a single sheet
and a strip of frames are the same problem.

**Finding the edges by texture, not exposure.** The obvious signal is
brightness, which is what croppy keys on, but it can't tell unexposed film from
a blown-out sky or a black shadow and it moves with every exposure change.
Variance is no better: a line crossing a smooth gradient — a sky, a wall, the
light table's own falloff — has a large spread while carrying no detail.

What works is **mean neighbour-to-neighbour difference along the line**. It sees
only local change, so a gradient scores near zero and picture detail scores high
regardless of exposure. Measured per column on the 120 strip:

| region | level | roughness |
| --- | --- | --- |
| picture | 0.19–0.51 | 0.029–0.074 |
| unexposed rebate | 0.67–0.78 | 0.0124–0.0141 |
| holder beyond the film | 0.004–0.017 | 0.0002–0.0013 |

Three populations, two clear gaps, and the ordering doesn't depend on whether
the film reads dark or light — so reversal film works the same way.

**Two failures the real negative found, which synthetic tests would not have.**

1. *A smooth bright wall inside the photograph* passed both the smoothness and
   the level test and cut the frame short by an eighth of its height. What
   separates it from a real edge is that exposed and unexposed film meet at a
   **step** — that discontinuity is what makes an edge visible at all — while a
   featureless part of a picture blends into its surroundings. Measured: 0.023
   for the false patch against 0.17, 0.31 and 0.39 for the three real edges.
2. The step has to be measured *at the transition*, not against the whole smooth
   run. A picture fading gradually into the rebate is one continuous run, and
   averaging over all of it borrows the rebate's brightness to justify stopping
   at the near end of the fade.

Both thresholds are relative to what the *picture* looks like, sampled around
the starting point rather than over the whole profile. Sampling the whole
profile is wrong whenever unexposed film occupies a large share of the view:
with a single sheet the profile median *is* the band level, so the level test
compares the band against itself and no edge is ever found. Caught by a test,
not by the samples — neither of those has that geometry.

**Results on the real captures:**

- 120 strip: 5248 × 5122 px, **aspect 1.024**, bounded on all four sides,
  matched against `120mm Rollei` at 2.4% — a 6×6 frame. The whole-picture
  bounding box, for comparison, spans several frames and reports 1.457.
- Negative with no visible edges: **refused**, where the strip detector claimed
  six separators.

**New:**

- `Sources/Scan/FrameFinder.swift` — the walk.
- `Sources/Scan/FilmProfile.swift` — per-line statistics and `ColorGrid`, the
  reusable sampling core. Colour is carried through, not just luminance, so the
  film base's own colour is available later for white balance.
- `Tests/ScanTests/FrameFinderTests.swift` — 10 tests: single sheet, strip with
  the middle frame picked, the starting point selecting a different frame,
  reversal polarity, running off the picture, refusing when nothing is visible,
  the smooth-patch regression, a scratch not ending the frame, and margins.
- `Sources/Debug/DebugCLI.swift` — `crop-profile`, which prints the row and
  column profiles as bars plus the walk's own decisions with the thresholds in
  force. The thresholds above were read off its output; they can't be reasoned
  out from first principles because they depend on the film, the light table and
  the exposure.

**Removed:** `CropDetector.detectFrameInStrip` and its tests, superseded.
`CropDetector.detect` stays for the coarse "is there film in view" question.

**Still to come on this feature:** the still-for-5-seconds trigger, the
interactive crop box, size locking across a session with the "reuse previous
crop size" button, and storing corners in scanned-image coordinates.

## 2026-07-30 — Fix the menu bar: an unusable View menu, and blank space in several others

The View menu opened, closed itself immediately, and couldn't be reopened.
Several other menus had blank space at the bottom.

**Measured rather than guessed.** SwiftUI's `commands` builder says what to
*add*; what AppKit ends up with is that merged with the standard macOS menus,
and the merge is not predictable from the source. So the app now dumps the
finished menu bar under `EOS_DEBUG=1`
(`FilmTetherApp.describeMenus`, written to `$TMPDIR/filmtether-menus.txt`),
flagging empty menus, doubled separators and separators at either end. That
turned four vague symptoms into an exact list:

```
File  [14 items]          ← every camera AND preview command
    ---------
    ---------  ⚠️ doubled
Edit  [13 items]          ← "Start Dictation…" ×2, "Emoji & Symbols" ×3
View  [0 items]  ⚠️ EMPTY — opens then closes
Help  [2 items]           ← "Toggle Sidebar", for a sidebar that doesn't exist
```

The empty View menu was the whole of that first symptom: a macOS menu with no
items opens and dismisses itself, and can't be reopened.

**Fixes:**

- `Sources/App/FilmTetherApp.swift` — everything that changes how the preview
  *looks* (rotation, invert, B&W, white balance, peaking, the zoom-area overlay)
  moved out of File and into View, via the `.toolbar` placement. File keeps the
  camera actions: Capture, Live View, Sync Camera Clock.
- `Sources/App/MenuBarTidy.swift` — an AppKit pass for the debris SwiftUI gives
  no control over: separators with nothing between them, duplicated system
  items, commands for features the app doesn't have, and empty menus.

  It re-runs on every menu-bar click rather than once at launch, because SwiftUI
  rebuilds menus whenever the state behind a title changes — and several titles
  here are state-dependent ("Hide/Show Zoom-Area Overlay", the current rotation
  angle) — so a one-shot tidy would be undone by the first rotation.
- `Sources/App/MenuBarTidy.swift` — window tabbing switched off
  (`NSWindow.allowsAutomaticWindowTabbing = false`). This is a single-window app
  tied to one camera over one USB connection, so a second tab could only ever
  show the same live view; "Hide Tab Bar" and "Show All Tabs" had no meaning in
  View, and the Window menu grew from 4 items to 16.

  It has to be switched off at the source rather than filtered out by the tidy,
  because AppKit inserts those items *while the menu is displaying* — after
  every hook available. Establishing that took four attempts, each disproved by
  leaving tabbing deliberately enabled and checking whether the report noticed:
  a dump at launch (after `update()` on every submenu), on the menu bar's
  `didBeginTracking`, and on each submenu's `didBeginTracking` all reported a
  clean View menu. Only `didEndTracking` sees them. Three of those would have
  been reported as "verified" on the strength of a probe that could not detect
  the problem.

Verified by driving a real menu-bar click via System Events, since a report with
no menu ever opened in front of it proves nothing: no warnings left, File down
to 5 items, Edit to 10, View 10 (including Enter Full Screen), Window 4, Help 1.

## 2026-07-30 — Scroll and middle-drag to pan the zoomed preview

Reaching another part of the negative meant travelling to the navigator box
every time. The scroll wheel now pans the preview directly at 100% and 500%, and
a middle-button drag grabs the picture and moves it with the pointer, with a
closed-hand cursor for the duration. Horizontal scrolling came along for free and
is worth keeping: at 100% a rotated frame is usually off-screen sideways too.

Both routes share one direction convention and one pan function. The drag takes
its delta from the pointer's window position rather than from `NSEvent.deltaY`,
whose sign for mouse movement is the opposite of the scroll events' — deriving
both the same way is what keeps them from disagreeing.

The image travels the distance scrolled, so the gesture feels the same at either
zoom even though it covers very different amounts of the negative.

At **500%** panning means moving the body's punch-in, which is a USB write
costing tens of milliseconds — and scroll events arrive far faster than that. So
the centre updates immediately (the navigator tracks the gesture) while the
camera moves are coalesced: one in flight at a time, with a dirty flag so the
*last* event of a burst is never the one that gets dropped.

**Two coordinate bugs found while doing this.** At 100% the pane shows a *window*
onto the frame, not the whole of it — so a click's position over the pane is not
its position in the frame. Two things were quietly relying on the wrong
assumption:

- The metering-box click layer would move the box somewhere the operator hadn't
  pointed. It's now off at 100%, which also leaves the pane free to receive the
  scroll events.
- The eyedropper would sample the wrong pixel. Picking is now unavailable at
  100%, with the button's help text saying why; Fit and 500% both show a whole
  frame and remain honest. Switching to 100% with the picker armed disarms it,
  the same guard inverting already had.

**Changed:**

- `Sources/Scan/PreviewViewport.swift` — `pannedCenter(_:byScroll:…)`, plus 5
  tests covering direction, that the image keeps up with the gesture, that a
  deeper zoom covers less ground, and edge clamping.
- `Sources/App/AppModel.swift` — `scrollPreview(by:)` and `scheduleCameraPan`.
- `Sources/App/LiveViewPane.swift` — `ImagePane.scrollWheel` and the
  `otherMouse*` handlers. Handled in AppKit because a scroll wheel isn't a
  SwiftUI gesture (and wrapping the pane in a `ScrollView` would hand it a
  content size we don't want), and because SwiftUI can't see the middle mouse
  button at all. Notched wheels report lines rather than points, so those are
  scaled up; trackpads report precise deltas already in points and are used
  as-is. The closed-hand cursor is push/pop-balanced with a flag and released if
  the view goes away mid-drag — `NSCursor.push()` is a stack, and an unbalanced
  pop leaks the cursor to the whole app.

## 2026-07-30 — The eyedropper now sets the camera's white balance, not just the preview's

Clicking the film base neutralised the *preview* and nothing else. The body kept
whatever temperature it had, so every RAW written during the session still
carried the full cast — which is the file the scan actually keeps.

The correction is now split between the two, because neither can do the whole
job:

- The **camera** takes the blue↔amber axis, as a colour temperature. That's the
  half that reaches the captured RAW.
- The **host** takes the green↔magenta residue, which a Kelvin control cannot
  express at all and which a film base has plenty of.

Splitting them also stops both from correcting the same axis and overshooting
by double, which is what applying the full `ChannelGains` alongside a camera-side
change would have done.

**Measuring the response instead of assuming it.** Converting a sampled colour
into a temperature needs to know how this body's rendered frames respond to a
change in `colortemperature`. Wien's approximation says `ln(R/B)` is linear in
`1/T` with a slope near 7993 K at 450/600 nm — but the camera hands over a
rendered JPEG, through a tone curve and a saturation boost, not radiance. So it
was measured: the new `wb-probe` debug command sweeps the temperature across the
body's whole range under live view, samples each frame, and fits the line.

On the R5, seven points from 2500 K to 10000 K: **slope 13272.8 K, R² = 0.9954**.
The response is two-thirds stronger than the physics alone predicts, so the
textbook constant would have overshot every click by that much. The fit's
quality also confirms the model shape is right — it's the constant that needed
measuring, not the equation.

Because the estimate is a *correction* relative to the current setting, whatever
the film base, the picture style and the sensor contribute cancels out of the
difference — the probe doesn't need a grey card, and the eyedropper converges on
repeated clicks.

**New:**

- `Sources/Scan/WhiteBalanceEstimate.swift` — the model: `kelvin(fromRed:…)`,
  `tintGains`, sRGB linearisation, and clamping/snapping to the body's real
  range (2500–10000 in hundreds, confirmed against the R5's 76 choices).
- `Tests/ScanTests/WhiteBalanceEstimateTests.swift` — 17 tests: direction,
  magnitude against the measured constant, that linearisation is actually
  applied, that tint gains leave the blue/amber axis alone and preserve
  brightness, and the refusals.
- `Sources/Debug/DebugCLI.swift` — `wb-probe`, which restores the body's
  original mode and temperature on the way out.

**Changed:**

- `Sources/App/AppModel.swift` — `sampleWhiteBalance` now estimates a
  temperature and writes it to the body, keeping only the tint on the host.
  `resetWhiteBalance` clears the host's part only; the camera's temperature is a
  camera setting and rewinding it silently would be a surprise.
- `Sources/App/ExposureBar.swift`, `Sources/App/FilmTetherApp.swift` — help text
  and the menu item renamed to say what each half actually does.

## 2026-07-30 — Zoomed preview fills the window, with a navigator to pan it

Zoomed in, the preview pane was still letterboxed to the frame's 3:2 shape, so
100% and 500% wasted the same space Fit does — and there was no way to reach any
part of the negative other than the middle.

Now at **100%** the pane fills the window and the frame is cropped to a window
with the *pane's* shape. **Fit** and **500%** still letterbox to the frame's
aspect ratio — at 500% because the body already sends just the magnified region
in its own 3:2 shape, so filling the pane could only mean throwing away pixels it
went to the trouble of magnifying. Whenever less than the whole negative is on
screen, a thumbnail of it appears in the bottom-right corner with a white box
marking the visible region; click or drag inside it to go somewhere else.

The two zoomed modes pan by different means, deliberately:

- **100%** is host-side. The camera streams the whole frame and the app crops a
  window out of it, so panning is a crop offset and costs nothing.
- **500%** moves the *body's* punch-in, because at 5× the camera streams only the
  magnified region — there are no other pixels to show. It routes through the
  existing `eoszoomposition` path that the arrow-key nudge already used, so
  there's one implementation of "point the body here".

That's also why the navigator holds the last frame that arrived while the body
was at fit rather than the current one: punched in, there is no whole frame to
draw an overview from.

**New:**

- `Sources/Scan/PreviewViewport.swift` — the viewport geometry, free of SwiftUI
  and libgphoto2 so it can be tested: `visibleRect`, `clampCenter` (an axis with
  nothing to pan along pins to the middle), `isPannable`, `thumbnailSize`, and
  `panCenter(forNavigatorPoint:)`.
- `Tests/ScanTests/PreviewViewportTests.swift` — 12 tests, including a round trip
  asserting the centre the navigator reports is the centre the visible window
  ends up at, so the indicator can't lie about what's shown.

**Changed:**

- `Sources/App/AppModel.swift` — `previewPanCenter`, `navigatorThumbnail`,
  `previewVisibleRegion`, `isPreviewPannable`, `setPreviewPanCenter`, and a
  normalized-rect image crop. `handleFrame` caches the whole-frame thumbnail and
  crops the displayed frame; the pan resets on zoom change and on stopping live
  view. `nudgeMeteringCenter` was refactored onto the shared
  `moveCameraZoomToMeteringCenter`.
- `Sources/App/LiveViewPane.swift` — the aspect-ratio letterbox now applies only
  at Fit, plus the new `NavigatorOverlay` view.

## 2026-07-29 — Fix Film Tether putting the camera into an uncorrectable blue cast

Every capture was coming out heavily blue, and it was this app's doing.

**What was wrong.** `setWhiteBalanceKelvin` wrote the `colortemperature` widget
and nothing else. It never set the white-balance *mode*, and every mode except
`Color Temperature` ignores that value outright — so the body kept whatever mode
it was in and derived its own temperature, while the app displayed a number that
had no bearing on the exposure.

The evidence from a sample CR3: EXIF records `Color Temperature: 5200` while
`Color Temp As Shot` was **2639**, with the mode left on
`Custom Whitebalance: PC-1`. `WB RGGB Levels As Shot` of
`1135 1024 1024 3013` shows the blue channel being multiplied nearly 3× —
roughly a 2600K error against a daylight light table, on every frame.

**Why it couldn't be undone from the app.** Film Tether had a Kelvin stepper but
**no white-balance mode control at all**. Once the body was in a PC-set custom
white balance there was nothing in the UI to show that, and nothing to change it
— the Kelvin stepper looked live but was inert.

**Fixes:**

- `Sources/Camera/CameraProperties.swift` — `setWhiteBalanceKelvin` now switches
  the body into Color Temperature mode before writing the value, so the number
  is the one actually applied. Best-effort on the mode: bodies not offering the
  choice still get the temperature written, which is no worse than before.
- `Sources/App/ExposureBar.swift` — a **WB Mode** picker, so Auto / Daylight /
  Color Temperature / a custom PC white balance are all visible and selectable,
  and a body stuck in PC-1 can be recovered without touching the camera.
- `Sources/App/ExposureBar.swift` — the temperature stepper greys out when the
  mode ignores it, with a tooltip naming the active mode, instead of appearing
  live while doing nothing.
- `Sources/App/AppModel.swift` — publishes `whiteBalanceChoices` (the choice
  list was already being fetched and then discarded) and adds
  `setWhiteBalanceMode` plus `kelvinIsActive`.

**Verified against the camera.** The body was found sitting in
`Custom Whitebalance: PC-1` with `colortemperature=2500` — exactly the floor of
the app's stepper range, which is how it got there. After the fix:

```
before: mode=Custom Whitebalance: PC-1  colortemperature=2500
after:  mode=Color Temperature          colortemperature=4500
```

and a capture taken immediately afterwards records
`White Balance: Manual Temperature (Kelvin)` with `Color Temp As Shot: 4504`.
Measuring the mean channels of the decoded frames:

| | R | G | B | B−R |
| --- | --- | --- | --- | --- |
| the reported blue sample | 0.295 | 0.486 | 0.712 | **+0.417** |
| after the fix | 0.575 | 0.567 | 0.532 | **−0.043** |

Confirmed visually too: the new capture renders as clean neutral monochrome.
The camera is left in Color Temperature mode at 4500K, which is roughly what the
light table needs — derived from the camera's own `Measured RGGB` in the sample,
interpolated against its reference WB tables.

- `Sources/Debug/DebugCLI.swift` — `set-kelvin K` exercises the real
  `setWhiteBalanceKelvin` path, mode switch included, and reports whether the
  mode actually ended up somewhere the value applies. `set-widget
  colortemperature N` deliberately won't do for this: it writes the raw widget
  and skips the mode handling, which was the broken part.

**Incidental finding, relevant to roadmap item 6 (CR3 support):** macOS ImageIO
decodes these CR3 files natively — `CGImageSourceCreateThumbnailAtIndex` on the
R5's output produced a correct image with no third-party code. The Canon CR3
spec may not need to be touched at all.

## 2026-07-29 — Auto-crop, part 1: film-size catalogue and crop detection

First half of roadmap item 1 — the analytical core, which is testable without a
camera. The interactive crop box, the "frame has been still for 5s" trigger, and
size locking across a session come next.

**Film-size catalogue** (`Sources/Scan/FilmSize.swift`) mirrors the website
database, **including its numeric IDs**, which travel over the REST API and into
the sidecar verbatim and must never be renumbered to suit local ordering. The
built-in list is a seed only, since the operator has to be able to edit it
in-app.

**Finding that shapes the whole feature: aspect ratio alone cannot identify
these formats.** `4x5` and `8x10` share an aspect ratio exactly, as do `35mm`
and `6x9`, and `5x7` / `2.25x3.25` / `11x14` / `3.25x4.25` all sit within a few
percent of their neighbours. Identifying a format therefore needs *absolute*
size, which needs a mm-per-pixel scale — and the camera can't report its height
above the copy stand.

So the matcher works in two modes: without a scale it returns a ranked list of
everything the shape permits and callers must expect more than one; with a scale
it separates them by real size. `FilmSizeMatcher.mmPerPixel(cropSize:isSize:)`
learns the scale from one negative the operator has confirmed, which stays valid
while the rig geometry is unchanged. Confirming a size after a rig adjustment
simply re-calibrates, so the arrangement is self-healing.

`35mm` and `35mm slide` are recorded as permanently indistinguishable: both are
24×36mm frames and the difference is the cardboard mount, so no measurement will
ever separate them and the operator must choose. `6x9` and `2.25x3.25` are
deliberately *not* in that group — they're within half a percent on overall size
but differ ~4% in shape, so a clean detection does favour one.

Two of my own errors here were caught by tests rather than by review, which is
why the dimensions are worth trusting: an early draft used invented per-format
"usable image area" figures that gave `4x5` and `8x10` a 1% difference in aspect
ratio, fabricating a distinction that doesn't physically exist. Nominal film
dimensions are now used consistently — consistency matters more than absolute
accuracy, because the scale is calibrated with the same numbers, so a systematic
offset cancels out. A second draft wrongly claimed `6x9`/`2.25x3.25` were
identical in shape; they aren't.

**Crop detection** (`Sources/Scan/CropDetector.swift`) estimates the background
from the border ring, marks pixels unlike it, and takes the bounding box of the
row/column projection profiles. Deliberately not edge detection: film grain,
dust and sprocket holes all generate edges in quantity. Working on projections
is what makes dust harmless — an isolated speck adds one count to its row and is
filtered by the coverage threshold, while a real film edge adds a count to every
row it spans. A median (not mean) background estimate keeps a negative that runs
off the frame edge from dragging the estimate toward the content. Analysis runs
on a 256px downsample, since the negative's edges are a large-scale feature and
this has to keep up with a live preview.

Detection is polarity-agnostic — it looks for *difference* from the background,
not brightness — because a dense negative is darker than the light table while a
masked holder is brighter. Both are tested, as is the low-contrast dense
negative that Alex flagged as the case that fools auto-crop.

**Roll film: picking one frame out of a strip.** Tested against a real 120
negative on the copy stand, the whole-negative detector was useless — roll film
isn't one negative with a tidy surround, it's a continuous strip running off both
sides of the picture, and the detector confidently returned the entire frame
(93.5% coverage) as if that were a crop.

`detectFrameInStrip` finds the frame under the lens instead. Three things had to
be right, and each was corrected by measurement rather than by reasoning:

1. **Which way the strip runs.** First attempt picked whichever axis found more
   separators, and chose wrong on the real strip — analysing across the wrong
   axis estimates the background from border pixels that are themselves image
   content, and the resulting garbage profile happily yields separators. The
   film's own long edges are the reliable signal: a strip is bounded across its
   width and runs off the picture along its length. (This only worked once a
   plain bug was fixed — `detect` computed its unbounded-edge set and then never
   passed it to the result, so it was always empty.)
2. **Uniformity is not sufficient to find the gaps.** Unexposed film carries no
   image so its variance collapses, which is the right idea, but on the real
   strip the median column deviation was 0.070 and the quietest column still
   0.028 — no threshold separates them cleanly.
3. **Level is the discriminator that works.** Unexposed film is *clear*, so it
   passes far more light than any exposed frame: the gaps measured 0.60–0.62
   against a strip median near 0.54. Requiring uniform **and** off-level finds
   them, and keeps a flat patch of sky inside a frame — uniform but at the usual
   level — from splitting a frame in two. Compared as an absolute difference so
   it also holds for reversal film, where the gap is dark instead.

On the live 120 strip this now reports a horizontal strip with 3 separators and a
638×613px frame, and the size matcher returns `120mm Rollei` as the only
candidate — correct. The 4% departure from square is the film's rebate: the
cross-axis extent is the full width of the film rather than the exposed image
area, which is a refinement still to make.

- `Tests/ScanTests/FilmSizeTests.swift`, `CropDetectorTests.swift` — 32 tests,
  including the catalogue's exact IDs and names (a renumbering would silently
  mislabel every scan already recorded), the ambiguity pairs, calibrate-then-
  identify across formats, dust rejection, and margin clamping so breathing room
  can't push corners outside the frame.
- `Sources/Debug/DebugCLI.swift` — `detect-crop [path]` runs detection on a JPEG
  or a fresh live-view frame and prints the rect, coverage, aspect and candidate
  formats. Synthetic tests only prove the arithmetic; thresholds have to be
  judged against real negatives on the real light table, and this is how that's
  done without going through the GUI. `Scan` added as a dependency of the debug
  target to make this possible.

## 2026-07-28 — Fix the window shrinking past its own controls, and a frozen clock readout

Two bugs reported after the previous change.

**The window could still be dragged too narrow, clipping the toolbar, and the
interface was cut off the bottom.** Three separate causes, all now measured
rather than estimated:

1. `LiveViewPane` carried `.layoutPriority(1)`, so SwiftUI sized it *first* and
   its `maxHeight: .infinity` swallowed the window; the toolbar and footer got
   whatever was left, which at small heights was nothing. Priority is now
   inverted — the chrome is sized first and the pane takes the remainder, which
   is what "LiveView eats all remaining space" was supposed to mean.
2. The toolbar's `.frame(maxWidth: .infinity, alignment: .leading)` made it
   horizontally *flexible*, which discards the minimum width it would otherwise
   report. Left alignment now comes from a trailing `Spacer(minLength: 0)`,
   which fills the same space while leaving the minimum intact.
3. SwiftUI's own content-derived window minimum was simply wrong, and this is
   the part that actually mattered: it reported **1280pt** while the icons-only
   toolbar genuinely needs **1514pt** — so the window could be dragged 234pt
   narrower than its own controls. `.windowResizability(.contentMinSize)` also
   re-applies that wrong value on later layout passes, overwriting anything set
   once at startup.

   `Sources/App/WindowSizing.swift` (new) fixes this by measuring the real
   icons-only bar at runtime from an offscreen, hidden copy and pinning
   `NSWindow.contentMinSize` to it, re-asserting as the layout settles and on
   every resize. Measured rather than hardcoded so it stays correct as buttons
   are added — a frozen constant is exactly how the 1280 got in. Verified by
   forcing the window to 300×300 and watching it settle back at 1515×550.

**"Click to re-sync" appeared to do nothing.** Three things were wrong on that
path, though none reproduced on the bench — see the caveat below.

- The write was the only camera write in `AppModel` not wrapped in
  `withLVPriority`. Every sibling (`setISO`, `setShutter`, `triggerAutofocus`,
  …) uses it because writes lose the USB pipe to the 30 FPS preview stream. It's
  now wrapped like the rest. A `clock-under-lv` probe added to the debug CLI
  showed the write actually surviving live view on this body either way, so this
  was latent rather than the observed cause — but an unwrapped write is a bug
  waiting on a slower body.
- Failures were swallowed. A failed write and a disconnected camera both took
  silent early-exit paths, so the button looked dead in exactly the case where
  something needed saying. Both now surface in the footer, as does success.
- The readout didn't refresh (see below), so even a *successful* sync left the
  displayed time unchanged, which on its own looks like a button that does
  nothing.

**Caveat: the reported symptom was not reproduced directly.** Against the camera,
the sync mechanism is provably fine — our sync corrected a deliberate 2.5-year
skew to the exact second. The three fixes above are the plausible causes in the
app layer; the new footer feedback means a recurrence will say what actually
failed instead of being silent.

**Found while testing: `cameraTZOffsetMinutes` has no effect on the R5.** The
`datetimeutc` write is rejected on this body and the `syncdatetimeutc` action
fallback is what really syncs the clock — and that action syncs to host and
discards the offset. Proven by requesting a 37-minute skew and getting a clock
that matched the host exactly. Plain syncing is unaffected. Documented on
`syncDateTimeToHostLocal` so the setting isn't reached for to fix an EXIF
timezone problem it cannot fix here.

**The camera clock readout was wrong, and ticked forward then jumped back.**
Reported precisely: opened at 08:30:04, counted up to 08:30:14, snapped back to
08:30:04, repeatedly — a 10-second sawtooth, matching the idle snapshot-refresh
interval.

**Root cause: the ptp2 driver caches the camera's clock for the life of the
session.** A `clock-watch` probe added to the debug CLI reads it once a second
within a single session: the value advanced **0 seconds over 12 seconds** of
wall time, with the host delta growing 1s per second. The app holds one
long-lived session, so every read after the first returns the connect-time
value; the one-shot `clock` CLI command looked healthy only because each
invocation opens a fresh session. That cached reading is also why the displayed
time never matched the system clock — it was frozen at whenever the app
connected.

An earlier attempt at this made it worse rather than better. Storing the
camera-vs-host *offset* and rebuilding `now + offset` in a one-second
`TimelineView` is the right shape — both clocks tick in real time, so the offset
is the stable quantity — but recomputing that offset from a **cached** reading
made it one second more negative every second, which is precisely what produced
the sawtooth.

The fix is to only recompute the offset from a reading that can be *proven*
fresh, i.e. one that differs from the previous read; an identical value means
we're looking at the cache and the existing offset is the better estimate. After
a sync the offset is asserted to zero rather than read back, since a successful
sync sets the camera to host time by definition and there's no guarantee the
cache reflects a write just made. The camera's own clock is accurate — measured
~1s over 14 hours — so an offset taken once at connect stays trustworthy.

Verified by dumping the offset sequence across refreshes: the raw reading sits
frozen at the connect-time value as expected, while the offset now holds steady
instead of falling by the refresh interval each time.

- `Sources/App/MainView.swift`, `WindowSizing.swift`, `FilmTetherApp.swift` —
  the layout fixes above.
- `Sources/App/AppModel.swift`, `StatusFooter.swift` — offset-based clock, plus
  the priority wrap and visible success/failure feedback on sync.
- `Sources/Camera/CameraProperties.swift` — documented the R5's rejected
  `datetimeutc` write and the resulting dead `tzOffsetMinutes`.
- `Sources/Debug/DebugCLI.swift` — two probes, both of which overturned a
  plausible-sounding theory instead of letting it stand:
  `clock-under-lv` skews the clock then syncs with and without the frame loop
  paused, which disproved USB contention; `clock-watch` polls the clock inside
  one session, which is what exposed the per-session cache. Neither bug would
  have been found by reading the code — the app-versus-CLI session lifetime is
  the entire difference.
- `Sources/App/FilmTetherApp.swift` — the `EOS_DEBUG=1` layout report now also
  writes to a temp file, since a GUI app has no useful stderr and unified
  logging wasn't readable from the shell. It's what caught the 1280-vs-1514 gap.

## 2026-07-28 — Negative inversion, black-and-white preview, click-to-set white balance

Roadmap items 5 and 8 plus preview inversion, built together because they're
the same thing mechanically: host-side processing of the live frame. All are
display corrections — the camera is never reconfigured and captured files are
never re-encoded — and all are recorded so the treatment can be replayed onto
the RAW later and reported to the server.

- **Invert** (Cmd-I, or the Negative/Positive toolbar button). Shows a negative
  as the positive image it will become. Judging framing, focus and exposure on
  an inverted image is guesswork.
- **B&W preview** (Cmd-B, or the Color/B&W toolbar button). Raw pixels off a
  black-and-white negative carry no meaningful colour, so showing them in
  colour is just noise to judge exposure and focus through.
- **Click-to-set white balance.** Arm the eyedropper, click the unexposed film
  base, and its cast is neutralised. Gains are per-channel rather than a colour
  temperature, because a film base is off-neutral on *both* axes and the
  camera's Kelvin-only control can slide blue↔amber but cannot touch
  green↔magenta at all. That's precisely why the correction lives on the host.

**Stage order is deliberate:** white balance → invert → monochrome → peaking.
White balance comes before inversion because the film base cast is a property
of the *negative*, so it's neutralised there and the result is then inverted —
that's the order film scanning wants. Invert and monochrome commute
(desaturation is linear, so `luma(1−c) == 1−luma(c)`). Peaking is last so its
highlights sit on top and keep their colour over a desaturated or inverted
frame. Verified on a real R5 frame: after white balance the sampled point sits
at level 0.368, and after inversion at 0.632 — exactly `1 − 0.368` — still
neutral to within JPEG rounding.

**One pass, not four.** Peaking used to decode the JPEG, filter it, re-encode
to JPEG, and hand that back to be decoded again. Adding three more effects that
way would have meant four decodes and three pointless lossy round-trips per
frame, at 30 fps. `PreviewPipeline` now decodes once, runs every enabled stage
as a single Core Image graph, and produces one bitmap.
`FocusPeaking` was refactored from JPEG-to-JPEG into a `CIImage` stage to suit.
When nothing is enabled the pipeline returns nil and the caller uses the raw
JPEG, so the common case still costs nothing.

**The load-bearing detail: colour management is deliberately disabled** in the
pipeline's `CIContext` (`workingColorSpace` of null). `PixelSampler` reads
gamma-encoded sRGB bytes to compute the gains, so Core Image has to apply them
in that same space. Measured on a synthetic film-base colour, applying gains
through a default (managed) context leaves a channel spread of **0.384** — the
correction barely lands, because a gain of k applied in linear space behaves
like k^(1/2.2). Through the unmanaged context the spread is **0.0000**. Verified
again on a real R5 preview frame: a warm cast of R 0.543 / G 0.372 / B 0.190
corrected to a spread of 0.0013, which is JPEG rounding.

A related trap found while testing: `CGColorSpaceCreateDeviceRGB()` is **not**
sRGB on macOS. Reading through it turned a pure sRGB red into
(0.98, 0.15, 0.20), which would have baked a phantom cast into every sample.
`PixelSampler` now names sRGB explicitly.

**Changes:**

The eyedropper samples the **unadjusted** frame, so a second click on the same
spot is a no-op rather than compounding the correction.

**White-balance picking is disabled while the preview is inverted.** It would
work — the eyedropper reads the original frame either way — but with a positive
on screen the film base is the *darkest* part of the picture rather than the
brightest, so the operator is being asked to click the opposite of what they've
learned to look for. That's a deliberate guard against picking the wrong spot,
not a technical limitation. Turning invert on while the eyedropper is armed also
disarms it: otherwise the button would grey out while the pane still sampled on
the next click.

- `Sources/Scan/PreviewAdjustments.swift` — new. `ChannelGains` (neutralising
  math, clamped so a near-black sample can't produce an enormous multiplier,
  refused outright below a usable level) and `PreviewAdjustments`.
- `Sources/Scan/PixelSampler.swift` — new. Averages a 9×9 patch rather than
  reading one pixel, which is what makes repeated clicks on the same film base
  agree instead of chasing grain.
- `Tests/ScanTests/PreviewAdjustmentsTests.swift`, `PixelSamplerTests.swift` —
  17 tests, including that the gains actually neutralise the colour they came
  from, that brightness is preserved so correcting isn't also an exposure
  change, and quadrant tests pinning the y-down/top-left sampling convention.
- `Sources/App/PreviewPipeline.swift` — new. The single pass, plus the
  eyedropper's sampling entry point.
- `Sources/App/FocusPeaking.swift` — `apply(toJPEG:)` became `overlay(on:)`.
- `Sources/App/AppModel.swift` — adjustment state, eyedropper arming, sampling
  against the **unadjusted** frame (sampling the corrected preview would
  compound, so a second click would drift instead of being a no-op), and a
  short-lived footer notice so a refused sample doesn't look like a dead click.
- `Sources/App/AppSettings.swift` — both persisted; they're properties of the
  film being scanned, not of the app session.
- `Sources/App/LiveViewPane.swift` — while armed, the eyedropper takes the whole
  pane so it can't fight the metering box over the same click; the point is
  un-rotated before sampling. The pointer becomes a crosshair so the pixel about
  to be sampled is unambiguous. `NSCursor.push()` is a stack, so the layer
  guards both directions with a flag and pops on `onDisappear` — taking a sample
  disarms the picker, which tears the layer down while the pointer is still
  inside it, so no hover-exit ever arrives and an unguarded push would leak the
  crosshair to the whole app.
- `Sources/App/ExposureBar.swift`, `FilmTetherApp.swift`, `StatusFooter.swift` —
  buttons, menu items (including Reset White Balance), and footer readouts.
- `Sources/App/ExposureBar.swift` — the live-view button now reads as current
  state ("Live View ON") rather than as the action it performs ("Stop Live
  View"). Every other toggle in the bar already showed state, so this was the
  odd one out; an audit confirmed the rest were consistent. Menu items keep
  command phrasing, which is the macOS convention for menus.
- `Sources/App/ExposureBar.swift`, `MainView.swift`, `FilmTetherApp.swift` —
  responsive toolbar. Below 1400pt of bar width the secondary toggles (invert,
  B&W, white balance, peaking, box) collapse to icons alone; capture, live view,
  zoom and rotation keep their text at every size. The last two have to: they
  double as readouts and their value — the angle, the fit percentage — can't be
  shown by an icon. Collapsing the rest costs nothing readability-wise because
  each icon already encodes its own on/off state, and each button has a `.help`
  tooltip naming it.

  **No pixel thresholds anywhere in this.** A first attempt used a hand-guessed
  1400pt threshold with a 1150pt window minimum, and both numbers were wrong in
  the direction that hurts: the labelled bar actually needs more than 1400, so
  labels stayed on while being clipped across a wide band of window sizes, and
  1150 was ~130pt below what the bar needs even in its compact form, so the
  window could be dragged narrow enough to lose controls entirely.

  The fix removes the guessing rather than re-tuning it:

  - `ViewThatFits(in: .horizontal)` picks the labelled bar when it fits and the
    icons-only bar otherwise, so the switch lands exactly where clipping would
    have started. This must not sit inside a horizontal `ScrollView` — a scroll
    view offers unlimited width, so the labelled variant would always "fit" and
    the compact one would never be chosen.
  - The `ScrollView` is gone, which is also what stops buttons being scrolled
    out of sight.
  - The window's explicit `minWidth` is gone too. With no scroll view absorbing
    it, the compact bar's own intrinsic width propagates up as the content
    minimum, and `.windowResizability(.contentMinSize)` makes that the window
    minimum. **Measured at 1280×852** — so the window physically cannot be made
    narrow enough to hide a control, and the figure stays correct on its own as
    buttons are added later instead of silently rotting.
  - `AppDelegate` gained an `EOS_DEBUG=1` report of the window's enforced
    minimum (unified logging plus a temp file, since a GUI app has no useful
    stderr). That measurement is what confirmed the 1280 above, and it makes a
    future regression visible rather than silent.

  Zoom also moved to sit beside the live-view button, which puts all four
  always-labelled controls together in one group.
- `README.md` — documented both.

## 2026-07-28 — Verified "Sync Camera Clock to Host" on the Canon R5

No behaviour change — this entry records a hardware verification, because the
clock-sync code was written entirely against the 7D and had never been tested
on the R5.

**Result: it works unmodified.** A clock deliberately skewed by an hour was
corrected to within a second, and EXIF `DateTimeOriginal` on the resulting CR3
matched host wall clock (`-07:00`, Los Angeles, DST on). The 7D-era
`cameraTZOffsetMinutes` workaround is *not* needed on this body; leave it at 0.

**What the R5 actually exposes**, versus the 7D's single `datetimeutc`:

| leaf | type | R5 behaviour |
| --- | --- | --- |
| `settings/datetime` | DATE | camera **local** clock; reads fine, **writes silently ignored** |
| `settings/datetimeutc` | DATE | camera **UTC** clock; reads and writes both work |
| `actions/syncdatetime` | TOGGLE | present |
| `actions/syncdatetimeutc` | TOGGLE | present |

Two things worth carrying forward:

- `settings/datetime` advertises `Readonly: 0` and accepts a write with no
  error, then leaves the value untouched. `syncDateTimeToHostLocal` writes
  `datetimeutc`, which is the one that takes — so this is a trap for a future
  "simplification", not a live bug. Noted in the function's doc comment.
- The read path in `snapshot()` reads `datetime`, and a prior worry was that it
  might come back nil on the R5 the way it does on a 7D. It doesn't: the leaf
  exists and reports correctly, so the footer clock and its drift indicator
  work on this body.

- `Sources/Camera/CameraProperties.swift` — documented the R5 findings on
  `syncDateTimeToHostLocal`. Comment only.

## 2026-07-28 — Preview zoom as percentages, with a Fit mode (and a layout fix)

**The bug first:** rotating the preview pushed the exposure toolbar and status
footer off the bottom of the window. `NSImageView` publishes the image's pixel
size as its `intrinsicContentSize`, and SwiftUI honours that — so a rotated
(tall) frame grew the `VStack` past the window height. The enclosing
`aspectRatio` already decides how big the pane should be, so `ImagePane` now
opts out of intrinsic sizing entirely (`NSView.noIntrinsicMetric` on both axes)
and clips its layer. The window is not resized; the layout simply stays inside
it, which is also what keeps the interface intact at 100% where the image is
routinely larger than the pane.

**The zoom control** was a two-state toggle labelled "Zoom 1× / Zoom 5×". It's
now a three-state cycle labelled in percentages, since percentages are what
scanning software speaks:

- **Fit (N%)** — the whole frame scaled to the pane. Default. N is computed from
  real laid-out geometry, so it updates on window resize *and* on rotation: the
  same frame turned on its side fits at a genuinely different percentage.
- **100%** — one frame pixel per point, no scaling. The honest reference view.
- **500%** — the camera's own sensor punch-in, as before. Worth stressing that
  this is real sensor detail, not an upscale of the preview JPEG, which is why
  it stays bound to `eoszoom` rather than becoming a host-side scale.

Fit and 100% are both host-side scaling of the same full-frame stream, so
switching between them costs no USB traffic at all — only entering or leaving
500% talks to the body.

**Changes:**

- `Sources/Scan/PreviewZoom.swift` — new. The three states, cycle order, labels,
  and the pure fit-percentage calculation.
- `Tests/ScanTests/PreviewZoomTests.swift` — 8 tests, including one that pins
  the "rotation recalculates the zoom" requirement as arithmetic: the same frame
  in the same pane fits at 75% landscape and 50% portrait.
- `Sources/App/LiveViewPane.swift` — the intrinsic-size fix and layer clipping;
  `.scaleNone` at 100% vs `.scaleProportionallyUpOrDown` otherwise; reports its
  laid-out size to the model so the Fit percentage can be real.
- `Sources/App/AppModel.swift` — `previewZoom`, `previewPaneSize`,
  `previewFitPercent`, `previewZoomLabel`, and the cycle/set actions. Session
  state, not persisted: Fit is the right thing to land on each time. Also fixes
  momentary Shift-hold, which used to dump you at Fit on release even if you'd
  been at 100%; it now restores the zoom you came from.
- `Sources/App/ExposureBar.swift` — the button cycles instead of toggling, fixed
  width so it doesn't twitch as the percentage changes mid-resize.
- `Sources/App/StatusFooter.swift` — readout follows the new labels.

## 2026-07-27 — Rotate the live preview in 90° increments

First item of the film-scanning feature roadmap. The preview can now be turned
a quarter turn at a time so the negative reads right-way-up on screen no matter
how the copy stand and the film holder are oriented.

Rotation is a **display transform only** — nothing is written to the camera and
captured files keep the body's native orientation. The value is persisted, both
because a scanning rig's orientation is fixed for a whole session and because
the rotation has to travel with each scan as metadata later (roadmap items 3
and 7).

**Design note — why everything else stays in sensor space:** the rotation is
applied as the very last step of frame composition, after the zoom box has been
drawn in. Metering centre, the measured `eoszoomposition` calibration, focus
peaking, and the crop geometry still to come all keep working in unrotated
sensor coordinates, so none of that hard-won calibration had to be re-measured.
Only two places know rotation exists: the final blit, and the pointer/arrow-key
mapping that converts what the user did on screen back into sensor space.

**Changes:**

- `Sources/Scan/` — **new library target** for the film-scanning domain model.
  It's free of libgphoto2 and SwiftUI on purpose: `AppModel` is `@MainActor`
  and window-server-bound, so logic living there can't be unit-tested. Crop
  geometry, film sizes, and the sidecar payload will land here too.
- `Sources/Scan/PreviewRotation.swift` — the rotation type. Quarter-turn
  cycling, the sensor↔display point mapping and its direction-only variant for
  arrow keys, aspect-ratio flipping, and an exact (non-resampling) CGImage
  rotation.
- `Tests/ScanTests/PreviewRotationTests.swift` — 12 tests. Beyond the round-trip
  and cycling properties, one test marks a single pixel and asserts where it
  lands after each turn; that's what actually pins down the sign of the rotation
  angle, since a CGBitmapContext is y-up and a *visual* clockwise turn is a
  negative angle there.
- `Package.swift` — registered the `Scan` target + `ScanTests`, and added `Scan`
  as an `App` dependency.
- `Sources/App/AppSettings.swift` — `previewRotation`, persisted. A missing key
  reads as 0, which is exactly `.none`, so no migration was needed.
- `Sources/App/AppModel.swift` — `previewRotation` / `previewAspectRatio` and
  the two rotate actions; frame composition rotates last; arrow-key nudges of
  the zoom box now map the pressed direction through the rotation, so Up still
  moves the box up on screen at every orientation.
- `Sources/App/LiveViewPane.swift` — pane letterboxes to 2:3 instead of 3:2 on a
  quarter turn, and click/drag positions un-rotate before clamping (clamping in
  the wrong space would have pinned the wrong edges).
- `Sources/App/ExposureBar.swift` — a rotate button, sitting next to the live-view
  toggle, whose label doubles as the current-rotation readout. Fixed width, sized
  for the widest label ("270°") so the number is never clipped and the
  neighbouring buttons don't shuffle as the angle changes.
- `Sources/App/FilmTetherApp.swift` — Cmd-R rotates right, Cmd-Shift-R rotates
  left.
- `README.md` — documented the feature.

**Still open on this item:** the roadmap wants rotation remembered "until the
negative size changes". Negative size arrives with auto-crop, so `AppSettings`
carries a TODO to reset rotation on a size change once that concept exists.

## 2026-07-09 — Restore "RAW + L" / "cRAW + L" to the Format menu (libgphoto2 patch)

**Problem:** On the R5, the Format menu offered every quality combo except
`RAW + L` and `cRAW + L`. The app shows exactly what libgphoto2's
`imageformat` widget reports, so the entries were missing at the driver
level, not in the app.

**Root cause (found against the live camera):** the R5 reports 14 supported
values for the EOS ImageFormat PTP property. libgphoto2's
`ptp_unpack_EOS_ImageFormat` condenses each value's 1–2 records
(type/size/compression) into a u16, and marks "no second record" by checking
`size == 0 && compression == 0`. On bodies using the user/custom JPEG
compression scheme (the R5 among them), large JPEG "L" is *exactly* size 0 +
compression 0 — so real `RAW + L` / `cRAW + L` entries collapsed into plain
`RAW`/`cRAW` duplicates and vanished from the choice list. The same bug made
the current value read back as "RAW" whenever the body was set to RAW+L
(setting the combo already worked; only the decode was lossy). Bug confirmed
present in libgphoto2 2.5.34 and on master as of this date.

**Fix:** one-line patch to `ptp_unpack_EOS_ImageFormat` — decide "second
record absent" from the record count the camera itself reports instead of
sniffing zero values. Verified on the R5: all 14 choices decode (including
both `+ L` combos) and each round-trips through set + readback. Worth
submitting upstream to gphoto/libgphoto2.

**Changes:**

- `patches/eos-imageformat-L-combos.diff` — the libgphoto2 patch, with a
  full explanation in its header.
- `scripts/build-patched-camlib.sh` — downloads the libgphoto2 source
  matching the installed brew version, applies the patch, builds just the
  ptp2 camlib, relinks it against brew's dylibs, and installs it at
  `vendor/camlibs/<version>/ptp2.so` (gitignored build artifact).
- `Makefile` — new `make patched-camlib` target; `make debug`/`debug-test`
  route the headless CLI through the patched camlib when present (via the
  `CAMLIBS` env var libgphoto2 honors).
- `scripts/bundle.sh` — prefers `vendor/camlibs/<version>/ptp2.so` over the
  stock brew camlib when the versions match. Native builds only;
  compat/universal builds keep the stock bottle camlibs (different OS/arch).
  A brew upgrade to a new libgphoto2 version silently falls back to stock
  (menu loses the two combos again) until the script is re-run.
- `.gitignore` — added `vendor/` and `.camlib-build/`.
- `README.md` — documented `make patched-camlib`.

## 2026-07-09 — Always save extensions uppercase

Saved filenames now always get an UPPERCASE extension (`.CR3`, `.JPG`),
regardless of the case the camera's filename or the user's pattern used.

- `Sources/Camera/CameraCapture.swift` — `resolveFilename` uppercases
  `cameraExtension` on entry, and the save-time extension correction now
  compares exactly (not case-insensitively) so a lowercase literal like
  `.cr3` in a pattern is also normalized.
- `Tests/CameraTests/FilenameTemplateTests.swift` — two new tests
  (lowercase camera extension, lowercase literal pattern extension).

## 2026-07-09 — Debug CLI: `choices` command + stderr libgphoto2 logging

Diagnostics added while chasing the Format-menu bug:

- `Sources/Debug/DebugCLI.swift` — new `choices NAME` subcommand dumps a
  RADIO/MENU widget's full choice list plus current value (the app's pickers
  show exactly these strings). With `EOS_DEBUG=1` the CLI now pipes
  libgphoto2's internal logging to stderr (the GUI app bridges to unified
  logging instead; a headless CLI wants greppable stderr).

**Note:** Homebrew's libgphoto2 is built with `--disable-debug`, which
compiles libgphoto2's internal logging out entirely — so `EOS_DEBUG=1` shows
libgphoto2 messages only from the port/core layers, not the ptp2 camlib, and
the same applies to the GUI's `make run-debug` bridge. Diagnosing the decode
bug required a local from-source build with logging enabled.

## 2026-07-08 — Save captures under the camera's true file type (Canon R5 CR3 fix)

**Problem:** On a Canon R5, captured files arrived named `.CR2` but Finder
reported them as 8-bit RGB / sRGB, while EOS Utility 3 delivered a proper
`.CR3` (16-bit / Display P3 when decoded). The app never converted anything —
it downloads the camera's bytes untouched — but two bugs mislabeled and
dropped files:

1. The filename pattern hardcoded a `.CR2` extension
   (`IMG_{ymd}_{hms}_{seq}.CR2`), so an R5's CR3 or JPEG bytes were saved
   under a lying `.CR2` name and macOS misidentified them.
2. With the body set to RAW+JPEG, `gp_camera_capture` returns only the first
   file the camera created (often the JPEG); the companion RAW was never
   downloaded. That first file — a real JPEG (8-bit, sRGB) — is what was
   landing on disk with a `.CR2` name.

**Changes:**

- `Sources/Camera/CameraCapture.swift`
  - The saved extension now always comes from the camera's own filename
    (`.CR2` on a 7D, `.CR3` on an R5, `.JPG` for JPEG quality). A new `{ext}`
    filename-pattern token resolves to it, and any literal extension in a
    pattern is corrected to the real one at save time (never trusts the
    pattern over the bytes).
  - After the primary download, the libgphoto2 event queue is drained for
    queued `FILE_ADDED` events (up to 2 s, stops after 400 ms of silence) so
    RAW+JPEG captures save **both** files with the same base name, matching
    EOS Utility. Each on-camera copy is still deleted after download.
  - `CaptureResult` gained `allPaths` (every saved file); `path` is now the
    RAW when a pair was captured.
  - Download logic factored into a `downloadFile` helper; the on-camera
    filename is now logged.
  - `sanitizeFilename` empty-name fallback changed `IMG.CR2` → `IMG` (the
    true extension is appended afterward).
- `Sources/App/AppSettings.swift` — default pattern is now
  `IMG_{ymd}_{hms}_{seq}.{ext}`; one-time migration moves installs that had
  stored the old `.CR2` default to the new one (custom patterns untouched).
- `Sources/App/AppModel.swift` — `capturedFiles` records every file of a
  capture, not just the first.
- `Sources/App/SettingsView.swift` — capture-folder and filename-pattern help
  text updated for `{ext}` and RAW+JPEG behavior.
- `Sources/App/FilmTetherApp.swift` — menu help text no longer says "CR2".
- `Sources/Debug/DebugCLI.swift` — debug capture pattern uses `{ext}`; usage
  text updated.
- `Tests/CameraTests/FilenameTemplateTests.swift` — added tests for `{ext}`
  substitution, literal-extension correction, matching-extension passthrough,
  missing-extension append, and the nil-extension (Settings preview) path.
- `README.md` — RAW-capture bullet updated.

**Note on color:** the "16-bit RGB, Display P3" that EOS Utility's files show
is just how macOS reports a decoded CR3's raw sensor data. Film Tether saves
the identical bytes, so once the extension is truthful the metadata matches.

## 2026-07-08 — Repair the unit-test suite (pre-existing breakage)

`swift test` failed to compile on the current Swift toolchain, independent of
the capture fix above (33 errors on the pristine tree): tests call pure
`static` helpers on `@CameraActor` classes synchronously, which newer Swift
concurrency checking rejects. Fixed by marking those pure helpers
`nonisolated` (the project's existing convention, e.g.
`CameraCapture.resolveFilename`):

- `Sources/Camera/CameraSession.swift` — `parseFirmware(from:)`,
  `isFirmwareTooOld(_:)`, `knownBuggyFirmwares`.
- `Sources/Camera/LiveView.swift` — `parseJPEGDimensions(_:)`.
- `Sources/Camera/LiveZoom.swift` — `meanCenterPixelDifference(baseline:zoomed:)`,
  `decodeCenterLuminance(_:size:)`.
- `Tests/CameraTests/ZoomProbeMathTests.swift` —
  `testJPEGCropDownsizesCenter` asserted the cropped JPEG had fewer *bytes*
  than the source, which fails on modern ImageIO (fixed header/profile
  overhead of a 40×40 re-encode exceeds a 983-byte solid-gray source). It now
  decodes the crop and asserts the 40×40 dimensions directly.

Result: all 34 tests pass.

