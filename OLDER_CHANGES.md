# Older changes

Historical release notes for `dedup-rs`. The current release lives in [CHANGELOG.md](CHANGELOG.md).

## [3.2.0] - 2026-11-26

### Security

- Every release comes with a source SBOM (CycloneDX) and a Sigstore bundle of the build
  provenance of its files ([dedup-28](https://github.com/paxel/dedup-rs/issues/28)).
- Dependencies with known vulnerabilities are updated: rustix and url
  ([dedup-28](https://github.com/paxel/dedup-rs/issues/28)).

## [3.1.0] - 2026-11-07

### Changed

- Duplicates shows each group's copies side by side again, best copy on the left, instead of
  stacked rows.
- On a Wayland desktop, programs opened from dedup (viewers, the file manager) start on
  Wayland; only dedup's own window still uses X11 for drag-and-drop.
- With `DEDUP_WAYLAND=1` on a desktop that leaves window frames to the app (GNOME), the
  window gets a plain frame instead of the Adwaita one.

### Removed

- EXR images are no longer decoded, so the viewer shows no picture for them; they are
  still found as exact duplicates.

### Security

- Dependencies with known vulnerabilities are updated: zip, calamine (and its quick-xml), zstd,
  webbrowser and ctutils; yanked releases are replaced.
- A scan stops reading an archive's members at a million members or once they unpack to a
  thousand times the archive's size (at least 4 GiB); the archive is still indexed and the
  scan report names the cap.
- PDFs, spreadsheets and e-mails over 256 MiB, and office documents whose text unpacks past
  64 MiB, get no text fingerprint or text view instead of being read into memory whole.
- ffmpeg, ffprobe and poppler run with a deadline and an output cap and are stopped past
  either, so a crafted file can no longer stall a scan; ffmpeg may only open local files.
- A media file that crashes its audio decoder no longer takes the scan, the waveform view or
  the player with it; the file is indexed without a fingerprint.
- Every release file carries a signed build provenance attestation, checked with
  `gh attestation verify <file> -R paxel/dedup-rs`.
- The GUI toolkit is updated to egui 0.37, and a quick-xml with known vulnerabilities in its
  accessibility layer is replaced.
- The Adwaita window frame's unmaintained font parser (ttf-parser) is gone.

## [3.0.0] - 2026-10-20

### Changed

- **The tabs are gone; the app opens on a start page.** Your repositories are
  cards on the left — click a name chip to select one or many, or ALL /
  LOCAL / NONE for the lot — and every command is on one list on the right,
  grouped by intent: INVESTIGATE (browse, find duplicates or similar files,
  diff, check), MAINTAIN (update, prune, reorganize, and a repository's own
  rename, relocate, clone, remove, remote flag and group membership), MOVE
  (copy, move, sync, mirror, group sync) and CLEAN (dedupe against, purge by
  filter, empty directories). A command the selection does not allow is
  greyed and says why on hover. UPDATE and CHECK run on the selection at
  once; a repository edit opens on its card; every other command opens its
  view under a header strip that names the selection and the command, with
  the repositories already filled in, and the START bar on the strip returns
  to the start page with the selection kept. A backup group's frame carries
  SELECT GROUP, which selects the main and every backup at once and gives
  GROUP SYNC its direction. The card's padlock is the session lock.
- **A command asks only for what it still needs, right under its bar.** COPY,
  MOVE, SYNC or MIRROR on two repositories, and DEDUPE AGAINST, ask which
  selected repository the content comes from (one click on its chip; the
  rest are the targets, or the pool); FIND SIMILAR asks for its threshold;
  GO runs the command once every input has an answer. A backup group needs
  no roles. Changing the selection drops the pending command. The header
  strip says the inputs too, and the view underneath no longer shows its own
  repository pickers.
- **Favorites.** FAVORITE on the header strip saves the open command — its
  repositories, its inputs — under a name on the start page; one click
  reopens it on its preview, never past it. A favorite that cannot run today
  is greyed with the reason; right-click renames or deletes it. Favorites
  survive restarts.
- **One lifecycle vocabulary: PREVIEW, then APPLY.** Transfer and Grooming
  say PREVIEW (was REVIEW) and APPLY ALL (was RUN), and APPLY ALL is offered
  only once the plan is on the board — there is no longer a path from a
  specified command to a disk change that skips the preview. EMPTY
  DIRECTORIES gained a preview of the directories it would remove.
  Duplicates says APPLY MARKED (was DELETE MARKED). Keyboard: P previews,
  A applies.
- **Browse lists its files on the same board as every other result.** Each
  row carries the file's thumbnail, name, size, dimensions or duration, date
  and tag chips; a deleted file the index remembers reads blue. The SORT
  headers above the rows order them; a click selects (Ctrl toggles, Shift
  extends), a second click on the selected row opens the viewer. The board itself learned to be
  a listing: caller order, a selection and a cursor, tag chips, and a click
  on a file's name that counts as a click on its row.
- **Duplicates are rows on the board too.** The card grid is gone: each
  group is a band with its count, sizes and bulk controls (MARK ALL, MARK
  NONE, HIDE, ACCEPT GROUP, DELETE NOW), and under it one row per copy with
  the thumbnail, repo chip, path, size, dimensions or duration, date, BEST,
  the KEEP / DELETE mark, the read-only or accepted badge with its unlock
  menu, and the audio transport. A marked copy reads red with a WILL DELETE
  veil; archive evidence sits under the band. Clicking a row — its picture
  or its name — opens the viewer; the right-click menu is the same as before
  plus COPY NAME. Everything scrolls as one list instead of a sideways strip
  per group.
- **LCARS stays as the skin, not as layout law.** The palette, the
  condensed font and the stadium buttons remain; the elbow rail that ran
  down the left of every section is gone, so a section is a header bar with
  its body on a panel and every board gets the rail's width back. List
  headers and card stats read in sentence case (Commands, Investigate,
  Files, Updated); command names, buttons and badges stay uppercase.
- **The start page states the facts before you choose.** One line over the
  cards sums the repositories, files and bytes the app looks after. A card's
  UPDATED stat reads as people say it — "just now", "3 hours ago", "9 days
  ago" — with the exact time on hover, and a repository that has never been
  scanned wears a NEVER SCANNED badge until its first UPDATE. A RECENT row
  lists the newest changes the app made to your files, straight from the
  event log, beside the LOG button.

- **Audio has a seek bar, not a volume-slider lookalike.** The round-handled
  slider under a previewed track is gone. In Browse the position now runs
  along its own bar directly under the spectrogram — the same width as the
  picture, always there, the played part filled, a knob at the playhead that
  thickens as the pointer reaches it. Click or drag anywhere on it to seek.
  The audio rows in a Duplicates group carry the same bar.

- **A FIND, a REVIEW or a PREVIEW folds the selection sections instead of
  hiding them.** In Duplicates, Transfer and Grooming the selection sections
  used to be replaced by one summary line with a CHANGE button, so changing
  one thing meant bringing the whole selection back. Every section — the
  FILTER included — now folds to its own header bar, and clicking one flips
  just that section open again.
- **A quick FIND no longer costs two clicks.** The activity window now waits
  two seconds before it appears, so a search that answers in less than that
  never puts a modal on screen at all, and a FIND that finishes without problems reports in
  a notification card that expires by itself instead of a window to dismiss.
  A FIND that hit problems, or was cancelled, still ends in the report.

### Fixed

- **The top bar's buttons stay visible and reachable.** The LOG button floated
  in the top-right corner on top of whatever was underneath — STATUS, HELP,
  ABOUT and SETTINGS among them — and the notification cards started high
  enough to cover them too, so a run of cards could hide HELP for half a
  minute. LOG is now part of the top bar beside STATUS, with the same unread
  count, and the cards begin below the bar.
- **The activity window keeps one width while it works.** During an UPDATE or a
  transfer RUN the window grew and shrank with every file, because the phase
  line was as wide as the path it names. The window now takes 80 % of the app
  window, between 560 and 720 points wide, and a path too long for it loses its
  head — the file name at the end stays readable, and the whole path is in the
  tooltip.

## [0.8.0] - 2026-09-18

### Added

- **The activity window: long work runs alone, and shows itself.** A
  Duplicates FIND and DELETE MARKED now run in one central window that blocks
  the rest of the app while they work and shows what is happening — which
  index is being read, then "grouping images", "grouping videos", "grouping
  documents" and "comparing audio" with a percentage, elapsed time, an
  estimate of what is left, and each problem as it occurs — with a single
  CANCEL. When the work finishes the same window shows the result report.
  Nothing else that changes an index can start meanwhile, and a repository
  scan waits for it (and it for a scan). This is the first tab on the new
  standard ([ADR 0003](docs/adr/0003-every-action-reports-and-long-work-runs-alone.md));
  the other tabs follow one by one.
- **Notification cards and an event log.** A quick action — a group's DELETE
  NOW, an accept or un-accept — is answered at once by an animated card in
  the top-right corner naming the action, the file and the repository, with
  an unread count on the **LOG** button beside it. Every file the app
  deletes is appended to an event log (`events.jsonl` under the
  configuration directory, one JSON object per change, kept across
  restarts), and LOG opens it: newest first, with a filter box.
- **Transfer runs in the activity window and asks its questions in
  order.** REVIEW (every command, DIFF included) plans behind the activity
  window — "reading 'source'", "reading 'target'", "pairing files" with a
  percentage — and the window closes by itself once the board is ready. RUN,
  GROUP SYNC, GROUP SYNC BACK and the board's bulk actions run there too,
  naming each file as it is copied, moved or deleted, and end on the result
  report; the in-page run log and its CANCEL button are gone. A row's COPY,
  DELETE, RENAME, OVERWRITE, DEL ALL, KEEP 1 and APPLY answer with a
  notification card, and every file they change is in the event log. The
  tab now shows the command chips first, then SOURCE and TARGET as two
  panels side by side (DUPEPOOL below once a source is picked), then the
  command's options and the filter, and RUN last; after REVIEW or RUN the
  sections fold into one summary line with CHANGE.
- **Browse answers with cards.** Adding or removing a tag, a batch tag,
  writing ID3 tags into an audio file, and saving a turned image over its
  original in the viewer each answer with a notification card; the two that
  change the file also write an event-log line. This completes the standard
  across every tab.
- **Repository scans run in the activity window, one after another.**
  UPDATE / SCAN, CHECK, UPDATE ALL, UPDATE LOCAL and a group's UPDATE ALL
  are operations on the activity window: it names the repository and the
  file being hashed, counts up with a percentage, and — for UPDATE ALL —
  lists every repository on its own row with its progress and an estimate
  of what is left, then ends on one report. The scan queue, the per-card
  spinner and CANCEL, and the Status window's ACTIVITY list are gone; the
  window's CANCEL stops the whole batch. A scan that walked empty still
  asks before marking everything missing. RENAME, RELOCATE, DUPLICATE,
  DELETE, MARK REMOTE and the sync-group controls answer with a
  notification card.
- **Grooming runs in the activity window and asks its questions in
  order.** REVIEW plans behind the activity window and fills the board when
  the window closes; RUN (DEDUPE, PURGE, EMPTY DIRS, ORGANIZE, PRUNE) runs
  there too, naming each file as it is deleted or moved — EMPTY DIRS each
  repository as it is swept — and ends on the result report; the in-page
  run log and its CANCEL button are gone. A row's APPLY answers with a
  notification card, and every file changed is in the event log. The tab
  shows the tool chips first, then the repository (SOURCE and DUPEPOOL for
  DEDUPE), then the filter or the rules, and RUN last; after REVIEW or RUN
  the sections above fold into one summary line with CHANGE, and RUN stays
  reachable.
- **Duplicates asks its questions in order.** The tab shows the mode choice
  first — DUPLICATES or SIMILAR FILES, with the similarity threshold beside
  the SIMILAR chip and QUICK DELETE on the same row — then the repository
  chips once a mode is chosen, then the filter and FIND on one row once a
  repository is included. Flipping the mode keeps the repository pick. After
  a FIND the three sections fold into one summary line and CHANGE unfolds
  them.

### Changed

- **Similarity search reports its phases and compares audio on every
  core.** The search used to run silently and compare audio fingerprints one
  pair at a time; a large audiobook library looked frozen at 0 % for minutes.
  It now reports each phase with a percentage and scores the audio pairs in
  parallel, with the same groups as before.
- **Transfer plans report their phases and can be cancelled.** The core
  plan functions behind REVIEW (`plan_repo_diff`, `plan_sync`,
  `plan_sync_back`, `diff_print`, `plan_folder_export`) gained reporting
  variants that name the index being read, count the pairing, and stop on a
  cancelled token.
- **A group's delete now says which files could not be removed.** The
  delete counts carry every removed and every failed file by name, so the
  event log and the result report can list them.

### Removed

- **MERGE REST BY NAME** on the DIFF board, added in 0.7.0, is gone again.
  Pairing leftovers by file name produced thousands of guessed rows that did
  not fit the transfer workflow: each one had to be settled by hand, and the
  board gave no feedback beyond redrawing without the file. The Chromaprint
  audio matching that shipped alongside it stays.

### Fixed

- **Turning a page in Duplicates starts at the page's first group.** The
  list used to keep the previous page's scroll position, so page two opened
  wherever page one had been scrolled to and had to be scrolled back up.

## [0.7.0] - 2026-09-17

### Added

- **MERGE REST BY NAME on the DIFF board.** After a comparison (BY HASH or BY
  PATH), the leftovers only one side has can be paired by *file name*: the
  same chapter as MP3 here and M4B there, a photo renamed by another tool.
  Names are compared with folder and extension ignored, lookalike punctuation
  and zero-padding normalized, and the numbers and codes in a name treated as
  its identity — they must agree, in order, so chapter 5 never pairs with
  chapter 6; a pair forms only when each file is the other's single best
  match. Every guess becomes one row showing its
  **NAME MATCH** score and settles by hand like a conflict — OVERWRITE either
  way, DELETE either side, the viewer on click — or splits again with
  **UNPAIR**. Guesses never enter a bulk action; they are remade after each
  row action re-plans the board (minus what you unpaired) until the next
  REVIEW.

### Changed

- **Audio similarity now hears the recording, not the file.** The audio
  fingerprint used to be a hash of the first 100 KiB of the *encoded* stream,
  which no two codecs ever share — so an audiobook chapter as MP3 and the same
  chapter as M4B could never be found similar. Audio files now carry a
  Chromaprint acoustic fingerprint of their first two minutes of *decoded*
  sound, and similarity search groups the same recording across codecs,
  bitrates and containers (MP3, AAC/M4A/M4B, FLAC, Vorbis, WAV, ALAC built in;
  anything else — Opus, WMA, … — through `ffmpeg` when it is installed). Only
  files within 2 s of each other in duration are compared, and a match must
  cover most of both openings — a shared intro jingle is not a duplicate. The
  threshold slider governs audio like images: 100 % is a bit-exact match, and
  the score falls with the mean bit error of the aligned fingerprints.
- **Audio files re-fingerprint on the next scan.** The old chunk hash is
  dropped from the index (the stored duration survives); every audio file is
  re-read once, its first two minutes decoded, on the first update after the
  upgrade. Until a repository has been rescanned its audio does not take part
  in similarity search at all — nothing is grouped by the stale value.

### Fixed

- **HE-AAC audiobooks report their real length.** An `.m4b`/`.m4a` whose
  container runs at a different clock than its codec (HE-AAC at 22.05 kHz)
  was indexed at half its duration; the length now comes from the
  container's own time base, so such files show the right duration and fall
  inside the 2 s window their other editions are compared in.

## [0.6.0] - 2026-09-06

### Added

- **ACCEPT: contents allowed to repeat.** A podcast's per-folder `cover.jpg`
  (or any content you have decided may exist many times inside one
  repository) can be accepted, per repository, from the Duplicates tab: a
  copy's right-click menu offers **ACCEPT IN REPO**, and each group header an
  **ACCEPT GROUP** button that settles every repository present in one click.
  Accepted copies are protected like read-only ones — never preselected,
  never marked by AUTO-RESOLVE or MARK ALL, badged **accepted** on the card,
  and unlockable one file at a time when you do want one gone. A group whose
  every copy is accepted stays out of the list until **SHOW ACCEPTED** is
  turned on (the way back to un-accept it; the count of hidden groups is
  shown). The mark follows the content, not the path, so next month's episode
  folder with the same cover is accepted already; acceptance never crosses
  repositories, so the same cover in another repository is still an ordinary
  duplicate.
- **Accepted content is safe from every duplicate delete.** Grooming DEDUPE
  (and `dedup diff rm`) leave accepted source files alone and the REVIEW
  preview does not list them; `dedup repo dupes --delete` keeps every
  accepted copy.
- **`accepted:yes` / `accepted:no` filter condition** in the shared FILTER
  wizard and on the CLI, and an **accepted** badge in the Browse file panel.
- **`dedup accept <repo> [<path>...] [--rm]`** grants or withdraws the mark by
  path, and with no paths lists a repository's accepted contents with the
  files currently holding them; `dedup repo dupes` labels accepted copies.

## [0.5.0] - 2026-08-22

### Added

- **APPLY CHANGES: a third sink push mode.** Between ADD ONLY and MIRROR: the
  push copies what the sink lacks *and* deletes from the sink what the main
  itself deleted — the backup follows the main's edits, while files the main
  never had stay untouched. Picked per sink on the Repositories tab (the mode
  pill is now three chips); a locked APPLY CHANGES sink is excluded from the
  push just like a locked MIRROR sink.
- **EMPTY DIRS cleans a group's sinks with its main.** Sinks are not offered
  as groomable repositories, so their stale directory skeletons had no way to
  be cleaned; running EMPTY DIRS on a backup group's main now sweeps every
  sink in the same run (empty directories hold no data, so sink locks don't
  apply), and the run report says how many repositories were swept.
- **SHOW IN BROWSE on every duplicate copy.** Right-click (or long-press) a
  copy in the Duplicates tab and pick SHOW IN BROWSE: the app switches to the
  Browse tab with that file selected in its folder — judge a duplicate by the
  company it keeps (siblings, naming, the directory it lives in) without
  hunting for it by hand.
- **The Browse preview plays audio.** A selected track gets PLAY/PAUSE, its
  elapsed time, a seek bar, and a playhead drawn across the waveform or
  spectrogram. Playback stops when you leave the tab.
- **Every Browse preview opens the viewer.** Clicking the preview — an audio
  visual or a text/byte body, not just a picture — opens that file
  full-window in the shared single-file viewer.

### Fixed

- **Rows can be selected anywhere in the row, not only on an empty cell.** In
  the Browse file table (and any other list carrying a right-click Copy menu)
  clicks over most of a row did nothing: only the gaps between text picked the
  file. Rows now select wherever you click them.
- **AUTO-RESOLVE REST no longer leaves read-only-paired groups behind.** In a
  group holding one writable and one read-only copy, auto-resolve could end up
  marking nothing (it tried to mark the protected copy and was refused), so
  thousands of such groups survived every auto-resolve and only picked up
  marks page by page. It now keeps the protected copy and marks the writable
  duplicate — the same choice the group cards show.
- **`.m4b` audiobooks (and `.m4a`) are recognized as audio.** They live in the
  same MP4 container as video, so content-sniffing classified them
  "video/mp4" and they got the video treatment (which cannot work — there is
  no video stream). Audio-named MP4 files now detect as audio and get the
  full audio treatment: fingerprint, duration, waveform glyph and playback.
  Already-indexed audiobooks re-scan automatically on the next repository
  update — no manual action needed.
- **No more dead broken-image cells on review rows.** A file with no preview
  yet (and audio whose fingerprint failed, e.g. some audiobooks) showed an
  inert broken-image glyph you could not click. Such audio now falls back to
  the byte-view preview like other opaque files, and the placeholder shown
  while any preview is still loading is styled like a real cell (extension
  chip, no broken glyph) and opens the viewer on click like everything else.
- **EMPTY DIRS no longer tells you to press a REVIEW button it doesn't have** —
  its hint now says to press RUN.
- **DELETE MARKED no longer looks like it deleted only one file.** The
  deletion always worked, but the follow-up re-search instantly replaced the
  "Deleted 45 file(s)" message with the fresh group count while the new first
  page's automatic marks refilled the button — reading as if nothing had
  happened. The status line now keeps the deletion summary next to the new
  group count.

## [0.4.0] - 2026-08-17

### Fixed

- **Dropping folders onto the window now works on Wayland desktops.** The
  windowing library implements no drag-and-drop on Wayland at all, so dropped
  folders never reached the app. On a Wayland session that also offers an
  XWayland display the GUI now uses the X11 backend, where drag-and-drop
  works; set `DEDUP_WAYLAND=1` to keep the native Wayland backend (crisper
  fractional scaling) without drag-and-drop.
- **A review row with a real file on both sides always opens the side-by-side
  compare.** Clicking a GROUP SYNC BACK path-conflict row used to open only the
  sink's copy, leaving the main's occupying file unseen — exactly the pair the
  conflict asks you to judge. Now every review-board click resolves both sides:
  two existing files open the comparison (path conflicts, unchanged pairs),
  and only when the other side's file exists solely in the plan does the click
  fall back to the single-file view.
- **The menu entry survives a `brew upgrade`.** The self-registered launcher
  used to pin the versioned Cellar path (`…/Cellar/dedup/0.3.0/bin/dedup`),
  which the next upgrade deletes — the menu entry then failed until the new
  binary was started by hand once. A brew-installed binary now registers the
  stable `<prefix>/bin/dedup` symlink instead, which brew repoints on every
  upgrade.
- **One-sided grooming rows open the viewer too.** Clicking a PURGE or PRUNE
  row did nothing, and an ORGANIZE row could show a spurious "could not read
  both copies" error; both now open the file in the single-file viewer (an
  ORGANIZE row's right side is the same file's future home — there is no
  second file to compare).

## [0.3.0] - 2026-08-14

### Changed

- **REFRESH STATUS only checks reachability now.** It used to also queue a freshness
  check (a full directory walk) on every reachable repository — pressing it after
  reconnecting a drive buried you in scans to cancel, exactly the uninvited walking
  the remote flag exists to prevent. Now it just re-probes every repository's
  location/reachability and clears stale OFFLINE/MISSING states; staleness checking
  stays with CHECK and UPDATE.

### Fixed

- **A path collision is shown as a conflict, and gets an explicit OVERWRITE.** When a
  GROUP SYNC BACK candidate's path in the main is occupied by a *different* file, the
  row now shows it: the main's cell displays its own occupying file (amber DIFFERS on
  both sides) and offers **`< OVERWRITE`** — replace the main's file with the sink's,
  available only while the main is unlocked — instead of a `< COPY` the engine would
  silently refuse. The status line and RUN confirmation state the conflict count, and
  if a batch still skips such files, the result dialog now shows the skipped count and
  explains the collision — a promote that did nothing visible used to look like a bug.
- **A row's picture is clickable everywhere.** On every review board, clicking a
  thumbnail now opens the row in the viewer like clicking anywhere else on the row —
  the picture used to be the one dead spot.

## [0.2.1] - 2026-08-13

### Added

- **The app puts itself in the Linux application menu.** However dedup was installed —
  brew, tarball, AppImage, or a plain binary — launching the GUI once registers its
  launcher and icon in your user menu (and gives the window its proper Wayland icon).
  The entry follows the binary if it moves, and a launcher you wrote yourself is never
  touched.

### Fixed

- **Losing the audio device no longer floods the terminal or pins a core — and playback
  comes back.** When the output device disappears under a live stream (suspend/resume,
  switching outputs, an audio-server restart), the app used to print an ALSA error line
  endlessly, keep one CPU core at 100% retrying the dead stream, and stay silent until
  restart — even in a session that never played audio, since the output stream was held
  open from launch. Now the device is only opened when something actually plays, a loss
  is stated once, the dead stream is released, and the next play reconnects.

## [0.2.0] - 2026-08-12

### Added

- **Repositories can be marked remote — and skipped by the everyday rescan.** Each repository
  can be **marked remote** (your own judgement that it lives on a slow NFS or cloud mount —
  never auto-detected), and a new **UPDATE LOCAL** button rescans everything *except* the
  marked ones: the quick everyday rescan. The finished-scan summary states the hash work
  explicitly ("hashed N file(s), X MB"), so a slow scan shows whether the time went to
  hashing or just to walking a slow mount. Adding a backup to a group opens its editor
  directly under the ADD REPO button that summoned it.
- **Folder pickers remember where you were.** Every "choose a folder" dialog opens at the
  parent of the last folder you picked — never back at the home directory — and the memory
  survives restarts. Dialogs with an obvious anchor (exporting into a chosen target) start
  there instead.
- **Linux arm64 builds, and an AppImage.** Releases now also ship arm64 Linux artifacts
  alongside the existing x86_64 ones, and both architectures gain a distribution-independent
  **AppImage** download — `chmod +x`, run, no install — next to the `.deb` and the plain
  tarball.

### Fixed

- On a **GROUP SYNC** preview with several sinks, clicking a deletion row now opens that
  row's own sink's file; it used to open the file from the wrong repository.
- Returning to the **Browse** tab no longer re-warms the folder you were in: the read-ahead
  used to re-read gigabytes from a cloud mount on every tab return; now only entering a
  different folder starts a new warm-up.
- Durations past an hour read `1:15:03` instead of `75:03`, in the audio transport and on
  the video filmstrip's frame labels alike.
- A document opened in the first seconds after launch no longer silently misses its
  **Render** tab while LibreOffice is still being probed — the tab is offered, and a
  conversion that turns out impossible says so instead.

## [0.1.2] - 2026-08-12

### Added

- **One lock per repository protects its existing files everywhere.** Every repository starts
  **locked** each launch; the padlock on its chip — on every tab — toggles it. A lock means the
  repo's existing files cannot be deleted or overwritten from anywhere in the app: those buttons
  are withheld or disabled (with the reason on hover), MIRROR/MOVE runs that would lose data in a
  locked repo won't start, and a locked MIRROR sink can't be included in a GROUP SYNC push.
  **Adding files to a locked repo is always allowed** — the lock protects what exists, it never
  blocks gaining data. Unlocking is a per-session declaration that loss is acceptable there:
  destructive actions then run without further questions (batch runs keep their plan summaries).
- **A Status centre, so the app never fails silently.** A top-right **STATUS** button (with an
  amber unread badge) opens a health/activity panel. At launch it probes the things that break
  quietly — the **audio output device** (so "no sound and no error" is now a visible warning),
  **ffmpeg/ffprobe**, **pdftoppm**, and **LibreOffice** — and files a **Warning** for anything
  missing. A
  repository whose folder has gone (a disconnected drive, a closed cloud mount) files one
  **Critical** that clears when it returns. Every warning says **since when** it has been true
  (first seen, kept across repeats — "offline since Tuesday" stays Tuesday), and each can be
  **dismissed** with its trashcan (or all at once with **Clear all**; anything still wrong
  refiles on its next detection). Each entry has a **Copy** button (message + a system
  fingerprint) and there's **Copy full report** (adds the recent log) for bug tickets — clipboard
  only, nothing is sent anywhere. An **Activity** section lists running/queued **scans** with
  **Cancel**, so a long scan can be stopped without killing the app.
- **The viewer no longer renders an empty page for a file that isn't there.** When a file's drive
  is disconnected (a closed cloud folder, an ejected disk), the pane says **"This file isn't
  present — its drive may be disconnected"** instead of a blank preview.
- CLI (`dedup <command>`) and LCARS desktop app (`dedup` with no arguments).
- **Installable on all three desktop OSes.** Every release ships prebuilt artifacts: a
  Debian `.deb` and a plain tarball for Linux, a zip for Windows with **two executables**
  (`dedup.exe`, the console CLI, and `dedup-gui.exe`, which opens the app without a console
  window — the double-click target), and for macOS a drag-to-Applications **`dedup.app`
  bundle in a `.dmg`** (unsigned: right-click → Open on first launch) plus a plain tarball,
  for Apple silicon and Intel. Package channels track releases automatically:
  `brew install paxel/tap/dedup`, a Scoop bucket for Windows, and
  `cargo install dedup-rs-cli` from crates.io (the binary is `dedup`). External tools stay
  optional everywhere — ffmpeg, poppler and LibreOffice unlock their features when present.
- **Repositories** tab: create, rename, relocate, duplicate, remove and scan repositories, with per-repo stats and MIME breakdown.
- **Duplicates** tab: find exact or perceptually-similar duplicates across selected repos, review as file cards with a best-copy pick, and delete the rest; image/video/audio previews and a zoom/pan lightbox with A/B compare.
- **Every file gets a preview.** Text files show their **first lines** right on the card
  (review rows show a mini version — hover it for the full head). PDFs show their **actual
  first page** (rendered in the background via poppler). Everything else — databases,
  executables, unknown blobs — gets a **byte view**: the file's head bytes as a greyscale
  pattern (identical content looks identical) with the **extension in big colour-coded
  letters** across the middle, the same hue for the same extension everywhere. All previews
  load in the background; the interface never waits on a disk.
- **File state is painted on the preview — and a cell only talks about itself.** If a side
  has a file, its cell shows that file's preview, veiled only with its *own* state: red
  **WILL DELETE** on a file a plan removes, amber **MISSING** when it is gone from disk. The
  side a file will *arrive* at shows the incoming file's preview under green **NEW**; a side
  that once held exactly this content and deleted it shows a blue **WAS DELETED** tombstone
  cell — every repository remembers what it deleted (until PRUNE), so a COPY/SYNC/DIFF/GROUP
  SYNC preview warns before you silently resurrect a deletion (a plain COPY's engine even
  refuses to; that refusal used to be invisible, now it's a visible row). A conflicting
  target path shows **the occupying file itself** — you judge by looking at both files.
- **Bigger review previews.** Review-board rows grew their preview cell (48 → 64 px) with more
  breathing room, so text and image previews on the board are actually readable.
- **Side-enforced commands.** The review board's command column is split down a midline into
  two half-columns tinted in each side's colour: a command always sits on the side whose file
  it changes, so `DELETE`, `RENAME`, `KEEP 1` and `DEL ALL` need no L/R suffix — the column
  says it. Copies and overwrites sit on the receiving side, their arrow naming where the file
  flows from, and an empty half-column means nothing happens to that side.
- **Transfer** tab: copy, move or sync files between repos or into a dated folder, filtered by MIME/name/size; **GROUP SYNC** pushes a backup group's main to some or all of its sinks (each in its own ADD ONLY/MIRROR mode) when the source is a group's main; plus **DIFF**, a per-row side-by-side reconcile of two repositories.
- **Grooming** tab: dedupe against other repos, purge by filter, remove empty directories, reorganize by path templates, and prune missing records.
- **Browse** tab: directory-based index browser for one repo with tag annotations. A
  **Show deleted** toggle also lists the files the repo remembers but no longer holds
  (tombstones, in blue) — the dock states the fact and the last-modified date, so an
  offline listing's file can be traced to surviving copies. Any name or path label
  anywhere can be **right-clicked → Copy**. Review-board columns title themselves with
  the repo's path in the side's accent (the inverse of the viewer's filename elbow). Selecting
  a file starts a **folder read-ahead** in the background: neighbours' previews are generated
  nearest-first, and the files themselves are warmed (≤ 256 MB each, ~2 GB per folder) so a
  cloud mount (pCloud) pulls them into its local cache — stepping through a folder stays
  instant. Your own clicks always win the disk; changing folder or tab cancels it.
- `dedup repo <create|ls|rm|mv|rel|cp|update|dupes>`: manage repositories and run scans; `dupes` finds exact or `--threshold` perceptual duplicates.
- `dedup diff <print|cp|mv|rm|sync>`: compare a source repo against one or more reference repos by content and apply the differences.
- `dedup timeline <repos…> [--export <dir>]`: bucket files by date (EXIF, else mtime), optionally into a `<year>/<month>/` tree.
- `dedup report <repos…>`: Markdown triage report of counts, duplicates and flagged files.
- `dedup scan <repos…>`: flag likely-critical files (wallets, keys, vaults, documents).
- `dedup archive coverage`: report archive redundancy from what the last scan populated.
- Content identity by size + BLAKE3 hash, with per-kind perceptual fingerprints (image, video, PDF/office/text/eml, audio) for similarity; scans record EXIF date and file origin.
- **Compare videos across their whole timeline.** The viewer's **Video** tab shows an
  **aligned filmstrip** per side — 8 frames sampled evenly across each clip, cached so stepping
  through a group is instant — instead of a single first frame (which two different clips often
  share: black, a slate, a logo). Clicking the strip drops a **shared playhead** that decodes
  the exact frame of *both* clips at that moment, enlarged side by side (A@t | B@t). The
  playhead is **proportional** — a fraction of each clip's own length — so a trimmed or
  re-encoded copy stays aligned at the same relative moment instead of drifting. Once a moment
  is picked, **FLICKER** swaps the two clips' frames in place (Space toggles), the same
  in-place comparison images get.
- **Listen on the Audio tab, compare on the Spectrum tab.** The viewer's **Audio** tab is a
  real transport: each side's **waveform** with a moving **playhead**, an **elapsed / total**
  readout, and **click-to-seek** — click anywhere in the wave to play from that spot (on a
  pair, both sides stay in sync with one audible). The **Spectrum** tab holds the zoomable
  **spectrogram** comparison — the visual fingerprint — with the zoom/pan/flicker the other
  image tabs have. A video with an audio track gets both tabs for its extracted soundtrack
  (silent clips don't; needs `ffmpeg`).
- **Slow a track down without changing its pitch.** The viewer's audio transport has discrete
  speed stops — **0.25 / 0.5 / 0.75 / 1 / 1.5 / 2×** — that preserve pitch, so a slowed
  recording still sounds like itself while you confirm two tracks are the same take. The chosen
  speed applies to the synced A/B pair too, keeping both soundtracks aligned. The first use of
  a speed renders once and is cached; after that it is instant.
- **Pull a backup's changes back into the main.** A **GROUP SYNC BACK** command (the reverse
  of GROUP SYNC) reconciles one sink into its main: files you added straight to the backup are
  **promoted** in a batch (green), while files the main **deleted** that the sink still holds are
  shown as **resurrection** candidates (a blue mark) and never auto-promoted — you pull each
  one back on its own, so you recreate a mistaken deletion without silently undoing a real one.
  Each row is a full triage decision: **`< COPY`** pulls that one file into the main, and
  **`DELETE R`** removes it from the sink instead (shown only while the sink is unlocked) —
  everything the sink holds is either worth promoting or worth purging, in one pass. Clicking a
  row opens the file itself in the viewer.
- **Read a document, and compare what two documents say.** On the viewer's **Text** tab, a
  PDF, Word/OpenDocument file, spreadsheet, presentation, or email shows its **extracted
  words** instead of a hex dump. Comparing two documents lines up their content **side by side**
  and marks what changed — **green** where a line is on only one side, **amber** where a line's
  characters differ — so you can see whether two copies say the same thing. Nothing is declared
  identical; a document with no extractable text (scanned, encrypted, or empty) says so.
  Word/Office documents keep their paragraph breaks, so their content diffs line by line.
  Extraction runs in the background — a slow-to-parse PDF shows a short note for a moment
  instead of freezing the window.
- **See a document as it looks, side by side — page by page.** A **Render** tab rasterizes a
  document's pages on demand and shows them — its appearance, not its extracted words. A PDF
  renders directly; Word, spreadsheets, presentations, OpenDocument — and the legacy formats
  the Text tab can't read, **`.doc` and `.rtf`** — convert in the background via headless
  LibreOffice first (once per session per document). **Each side has its own page control**
  (prev/next, an editable page number beside that side's own page count, and a slider for
  sweeping), so an extra front page on one copy is lined up by hand — the counts are stated,
  and the tool never guesses which page maps to which. **FLICKER** (or `space`) swaps the two
  lined-up pages in place, so a shifted paragraph or changed figure jumps out. Pages render in
  the background — a huge book never freezes the app — and recent pages are kept so stepping
  back is instant. Needs `pdftoppm` (poppler) at runtime, plus LibreOffice for the non-PDF
  formats; absent a tool, the affected tab just doesn't appear (and the Status centre says
  why).
- **Separate Text and Hex tabs.** The viewer's **Text** tab shows *readable* content
  only — a document's extracted words or a plain-text file's text (two text files diff as
  content, aligned, not as bytes) — while the **Hex** tab shows the raw bytes of *every* file
  (a head dump, or the full-file aligned hex diff when comparing two). Comparing two files, the
  Hex tab shows the **whole file** as an **aligned, paginated hex diff**: equal bytes line up,
  an inserted run shows as a green gap on one side, and a substitution shows the differing bytes
  in amber on both — so an inserted header doesn't make everything after it read as different.
  **Jump to next/previous difference** skips long equal runs; a very large or
  pervasively-different pair degrades to a block-level match and **says so** rather than
  pretending. (Two near-duplicate scans that differ only in embedded metadata read as "same
  payload, header inserted".)
- **See the text hiding inside any file.** A **Strings** tab on the viewer shows the
  printable runs embedded in a file's bytes — an image's EXIF strings, an audio file's tags, a
  program's paths and banners. Comparing two files aligns their runs so shared embedded text
  lines up and each side's distinct runs stand out. Offered for every file.
- **Look inside archives, pull from them, and unlock them.** Clicking a
  zip/tar/tar.gz opens the shared viewer on an **Archive** tab listing its members; click a
  member to open it in place, rendered by its own type (an image as an image, text as text),
  and go back with BACK/Esc. The source archive is never modified. Archive members are indexed
  as part of the normal scan, gated by the same change-detection as every other file; an
  encrypted archive is indexed shallowly (member names and sizes, marked LOCKED).
- **Extract from an archive.** EXTRACT ALL (or a per-member control) writes members into a
  folder you pick — extract into a repository and the next scan indexes the contents as loose,
  triageable files. Extraction never overwrites an existing file (collisions get a `_N`
  suffix) and never touches the source.
- **Password-protected zips.** A locked archive lists its member names (from the zip
  directory) and offers **UNLOCK**: type the password and its members open and extract.
  **RECOVER** tries a built-in list of common passwords for the weak ones (honest ceiling — a
  strong password will not fall), and **EXPORT HASH** copies the archive's hash in hashcat's
  `$zip2$` format (mode 13600) for real GPU cracking elsewhere. Scoped to archives you hold
  and are entitled to.
- **Archive redundancy shows inline in Duplicates.** When a loose file's content also lives
  inside a zip, a read-only **evidence row** names the archive — and the delete confirmation
  **warns** (never blocks) when a delete would leave content surviving only inside an archive.
- **Light appearance.** Settings offers a **System / Light / Dark** appearance choice
  (Settings → Appearance). Dark is the default; Light is opt-in, and System follows your
  desktop's light/dark setting. Switching applies immediately and is remembered. The review
  board's colour vocabulary (grey unchanged, green only-here, red will-delete, amber differs)
  stays distinct in both appearances, and repository identicons keep their identity while
  adapting to stay legible on either background.
- **Compare and salvage metadata.** The Metadata tab highlights which EXIF/TIFF fields differ
  between the two sides, and **SAVE METADATA** writes a side's fields to a human-readable
  sidecar in a folder you pick — rescue the Title/Author/Keywords before deleting a copy. The
  tab lists **every EXIF field** an image carries — camera, capture date, exposure, GPS,
  whatever is in the file — read on demand, scrolling in its column.
- **A turned image can be saved to disk from the viewer.** After ROTATE / MIRROR on a
  writable file, **SAVE** offers the choice: **OVERWRITE** replaces the file in place
  (atomically — a failure cannot truncate it), or **SAVE COPY** writes a `_rot` sibling and
  leaves the original untouched. Either way the file **keeps its modified time** — a turned
  scan is still the same photograph from the same date — and when the image carries an EXIF
  capture date, the dialog can instead **stamp the file's date from EXIF**, for scans whose
  file date is only the day they were copied. An overwrite immediately re-hashes and
  re-indexes the file, so content identity follows the bytes.
- **ID3 tags are editable in the shared viewer** for a writable audio file — EDIT TAGS /
  SAVE TAGS on the Metadata tab, `T` as the shortcut, with values from every other candidate
  offered for adoption. Read-only repositories never offer an edit.
- **Filters can exclude.** Prefix any condition with `!` to invert it — `!name:*.mp3`
  keeps everything that is *not* an MP3, `!mime:image` everything that is not an image.
  Conditions still combine with AND, so `mime:image !name:*thumb*` reads "images, except
  thumbnails". In the filter wizard each condition has a **NOT** toggle and negated
  conditions read `NOT NAME: *.mp3` on their chip. A `!` inside a value stays literal, so
  `name:!important` still searches for that text.
- **Filters can ignore capitalisation.** The `Aa` toggle in the filter wizard (or a
  `case:insensitive` token in the expression) makes text conditions match regardless of case,
  so `*.jpg` also finds `PHOTO.JPG`. Matching is case-sensitive by default, and size and
  date conditions are unaffected.
- **One viewer for every file, everywhere.** Clicking any file — a duplicate card (or the
  typed placeholder a document shows), a review board row, a file in Browse, a DIFF conflict —
  opens the same full-window viewer, with the same representation tabs (Image, Video, Audio,
  Metadata, Text, Render, Strings, Hex, Archive), the same per-side switchers, and the actions
  of the place you came from: the Duplicates tab offers its DELETE / DELETE A / DELETE B mark
  pills, the DIFF board its OVERWRITE/DELETE commands. A file opens **alone**, filling the
  whole screen; **SHOW B** reveals a second side — always another candidate, never the file
  already shown — and **HIDE B** returns. Each side's top is a **read-only identity block**
  (bordered repo chip, the **bold file name** led by an accent cap, size/date/type), and every
  control sits in a **fixed action bar along the bottom** — navigate on the left, tools in the
  middle, the destructive action inset at the right — so a button never shifts under the cursor
  as the file name changes. The two sides are split by a **centre divider** and every side keeps
  a **fixed half**: a long name or a wide document line scrolls or clips within its own half
  instead of pushing the other side off-screen, and the file name is a **selectable** field that
  sticks to its end so the whole path can be dragged to the front and copied. With one
  file shown a compact switcher (`‹ 1 / 2 ›`) walks the whole group or listing; with two, each
  side's switcher skips the file the other side shows, and its position counts that side's
  candidates, never the group size. The title says whether you are comparing exact
  **duplicates** or a **SIMILAR** search (naming the threshold for a perceptual one), and a
  similar pair shows its own **`A ↔ B N%`** score so a loose match never poses as a byte-for-byte
  duplicate. **Flicker is single-file focus** — one file's facts and its rotate/mirror/save/delete,
  never both — and **SWAP** flips the image and all of that chrome together; the two panes of a
  byte comparison are **scroll-locked** to the same offset.
- **A locked ("Protected") repo lets you save a corrected copy.** The lock protects existing
  files, so **DELETE** and **overwrite-in-place** stay blocked — shown disabled with the reason
  rather than vanishing — but **save-as-a-new-copy** is allowed, since it only adds a file.
- Sync-group **mains are badged**: a **★ MAIN** pill on the repository card and a star badge on
  the shared repo chip, so an original is distinguishable from its backups on every tab —
  Repositories, Files, Grooming, Duplicates, Browse and the lightbox. On the **Repositories**
  tab a sync group is framed by its own **LCARS elbow section**, titled with the group name and
  holding the main and its sinks; ungrouped repositories stay bare cards.
- **One board for every preview and reconcile view.** Grooming's previews, Transfer's
  COPY / MOVE / SYNC / MIRROR / folder-export and GROUP SYNC previews, and Transfer's DIFF all
  share the same three-region layout, colour vocabulary, sort bar and virtualised scrolling.
  Commands sit in a centre column between the two sides and **act where they point** (a
  left-hand command in the left slot, `COPY >` beside `< COPY`, `DELETE L` beside `DELETE R`),
  and are never truncated. Path colour says the same thing everywhere: grey unchanged, green
  only-on-this-side, red will-be-deleted, amber differing. A per-row **HIDE** drops a row from
  the board and from what RUN will do. Sorting is an explicit bar (side · key · direction). A
  row is as tall as its content needs.
- **Grooming DEDUPE rows have a COMPARE button** and name the surviving copy. COMPARE opens
  the same comparison surface the Transfer DIFF board uses, so you can look at what a plan is
  about to delete beside the copy that will survive; the right side shows the surviving file in
  the pool, so a deletion list reads "this goes, because that stays". PURGE and PRUNE rows have
  no counterpart and stay one-sided.
- **DIFF has bulk actions over every listed row** — COPY MISSING in either direction and
  RENAME ALL L / R — for reconciling repositories with thousands of differences without
  clicking the same command a thousand times. Only actions the listed rows can use are offered,
  the confirmation states the exact count, hidden rows are left alone, and a partial failure
  reports how many succeeded and how many did not. In a BY HASH row DIFF **highlights the
  characters that differ between two names**, computed from the longest common subsequence, so
  inserting one character marks just that character; the shared parent directory is never
  painted, and highlighting never changes a row's height.
- **A scan that finds no files is refused instead of emptying the index.** An unmounted
  drive scans as an empty directory, and marking every entry missing there is unrecoverable —
  worse, an emptied sync-group main turns the next MIRROR push into a wipe of its sinks. The
  GUI asks before continuing (nothing is written unless you confirm) and the CLI requires
  `dedup repo update --force`. Emptying a repository on purpose still works; it now costs one
  explicit confirmation.
- Returning to the **Repositories** tab re-reads file counts and free space, so deleting
  duplicates on another tab is reflected immediately instead of leaving stale numbers.
- Comparing two audio files offers **DELETE A / DELETE B** directly in the player header, so a
  copy can be marked without leaving the comparison; a copy in a read-only repository shows a
  disabled, struck-through `… (Protected)` pill. Stepping through duplicate audio files while
  paused loads the copy you are looking at without resuming playback.
