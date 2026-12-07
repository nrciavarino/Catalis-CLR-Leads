# Compass Leads

Booth lead-capture app: scan attendee badges (QR or photo), cross-reference them against an
attendee list, flag anyone missing contact info, and export a Salesforce-ready CSV — all from
a phone browser, no app install required.

Built for a single conference booth used by multiple reps at once; every phone reads and writes
the same live data.

**Current version:** `v1.15.6` (shown in the app's header and Setup tab — always check this
matches what's in this repo before assuming a device is up to date)

---

## Features

- **Badge scanning** — QR codes (JSON payload, vCard, or a bare ID string), 1D barcodes
  (Code128/39, EAN, UPC, ITF, Codabar), or a photo read by Claude's vision API if a badge has no
  code at all. QR and barcode both run continuously off the same live camera view — nothing to
  pick or switch between, the app just recognizes whichever one is in frame
- **Business card photo reading** — the same "No QR — take photo" flow used for code-less badges
  also recognizes business cards; Claude decides which one it's looking at and reads back
  whatever name/company/title/email/phone it can find either way
- **Attendee cross-reference** — upload any CSV; name/company/email/phone columns are matched
  automatically however they're labeled, and anything else in the file becomes its own column.
  A search box above the attendee table filters by name or company as you type (any word order),
  so a long list is quick to scan for the person standing in front of you
- **Web-search fallback** — if a lead is missing contact info and the attendee list doesn't have
  it either, one tap searches public `.gov`/county-directory listings for it (opt-in, not
  automatic — it's a multi-second call and shouldn't slow down scanning). Once a search actually
  completes — whether it finds something or comes up empty — that lead remembers it was already
  tried, so reopening it shows "search again" instead of re-running a search that already ran. A
  failed/errored attempt (bad key, no connection) doesn't count, so that case still shows as a
  fresh, unsearched lead
- **Team activity** — a live card on the Leads tab showing total leads, matched-attendee count,
  missing-contact count, and a per-rep leaderboard for the current event
- **Prize-winner picker** — pulls one random lead from the current event and shows their name,
  company, and captured contact info as tap-to-act links (email/call/text); tap again for a
  re-draw
- **One-tap contact everywhere** — any email or phone number shown in the app (lead list, prize
  winner) is a live link — tap to email, call, or text straight from where it's displayed
- **Attendee table, sized for a phone — and for a bigger screen too** — on a phone, First/Last
  Name freeze in place on the left and the row-action buttons freeze on the right, so only the
  middle columns (Company, Email, Phone, and anything custom) scroll and the name stays visible
  the whole time. On a tablet/desktop-width screen (roughly 700px and up), Name unfreezes and
  sizes like any other column instead, since there's room to show every column without swiping
  and the fixed-width freeze was cramping and truncating names there
- **Click-to-sort attendee list** — tap any column header to sort the table by that column; tap
  again to reverse direction. The chosen column and direction are remembered on that device for
  next time
- **Resizable attendee columns** — drag the edge of any column header to widen or narrow it; the
  size is remembered per column on that device, so it doesn't reset the next time the table loads
- **Add an attendee straight to leads** — a quick action on each attendee row opens the same
  review/edit screen a badge scan would, prefilled with that attendee's info
- **Cross-event relationship memory** — if a lead's email, phone, or name+company matches
  someone captured at a *different* past event, the review screen surfaces it: which event, when,
  and what was noted. An email or phone match is shown as certain; a name+company-only match is
  flagged "verify" since names repeat. Only works for leads captured from v1.11.0 onward — see
  [Known limitations](#known-limitations)
- **Event analytics screen** — a deeper, current-event-only view with a bar-chart breakdown of
  Reason for Engagement and Current Software, plus totals and a leads-by-rep breakdown, reached
  from a button on the Leads tab
- **Larger text option** — a Setup-tab slider (100%–160%) that scales text size on form fields,
  labels, and the lead list, without touching the tab bar, event pill, or badges (so nothing
  overflows). Defaults to 120% for easier reading at a booth; each device remembers its own
  chosen size
- **Missing-contact flagging** — visually flagged on the lead card and in the CSV export, both
  at the moment of scanning and later when editing
- **Duplicate-scan detection** — warns if someone else on the team already scanned this name
- **Editable competitor list** — the "current software" dropdown is a shared, editable list, not
  hardcoded
- **Editable engagement-reason list** — same pattern for "why did this person stop by" (defaults:
  Saw a demo, Existing Customer, Interested in Learning more, Drawing registrant)
- **Multiple events, per-device** — each phone stays on whichever event it picks until that rep
  changes it, so reps at different conferences at the same time can each work their own event.
  Reps who are both on the same event still share leads, attendees, and duplicate warnings live.
  Add, rename, or delete events from the Events tab; a brand-new device with no choice yet falls
  back to whatever event was most recently made active anywhere on the team
- **In-app help** — a single "What do you need help with?" menu in the Setup tab, collapsed by
  default — tap it to expand the full list of topics (event switcher, photo reading, sync dot,
  lead badges, CSV export, attendee-list matching, duplicate warnings, web contact lookup,
  current-software field, team activity, prize winner, event analytics), then tap any topic for
  a plain-English explanation without leaving the screen
- **Salesforce-ready export** — CSV with First/Last Name, Company, Title, Email, Phone, Lead
  Source, Contact Source, and more
- **Installable** — "Add to Home Screen" on iOS/Android for an app-like icon, no App Store
- **One-tap team setup** — generate a link with your Firebase config + API key baked in; anyone
  who opens it is fully configured, no copy-pasting

## How it's built

- **`index.html`** is the entire app — plain HTML/CSS/JS, no build step, no framework
- **[Firestore](https://firebase.google.com/docs/firestore)** (Firebase, free tier) is the shared
  database — every phone reads/writes the same events, leads, and attendees in real time
- **Anthropic API**, called directly from the browser with your own API key
  (`anthropic-dangerous-direct-browser-access`), for:
  - reading badge photos (vision)
  - the optional web-search contact lookup (`web_search` tool)
- **[qr-scanner](https://github.com/nimiq/qr-scanner)** for QR decoding, running continuously
  against the live camera view
- **[@zxing/library](https://github.com/zxing-js/library)** (loaded directly, not the `@zxing/browser`
  wrapper — see the v1.11.3 changelog entry) for 1D barcode decoding (Code128/39,
  EAN, UPC, ITF, Codabar) — a second, independent check against that same camera view on a
  ~450ms interval, so QR and barcode both work without the rep picking a mode. Loaded
  defensively: if this script fails to load, or its API doesn't match what's expected, barcode
  detection stays off, QR scanning is completely unaffected, and (since v1.13.4) the scan screen
  says "barcode reading unavailable" and the browser console logs why
- **[PapaParse](https://www.papaparse.com/)** for CSV import/export
- Hosted anywhere static (GitHub Pages, Firebase Hosting, Netlify) — camera access requires
  HTTPS, so it won't work opened directly from a local file

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `manifest.json` | PWA manifest, enables "Add to Home Screen" on Android |
| `service-worker.js` | Minimal service worker, exists only so Chrome treats the app as installable (it does no caching, so the app is not usable offline) |
| `ROADMAP.md` | Open backlog with a 1–5 lift/effort estimate per item, plus platform-hardening items identified for a production handoff |
| `icon-192.png`, `icon-512.png` | Home-screen icons |
| `test-badges.html`, `test-badges-2.html` | Printable/on-screen-scannable fake badges for testing the scan flow (QR, vCard, barcode, no-code, varied colors/layouts) |
| `sample-attendees.csv`, `sample-attendees-2.csv` | Sample attendee lists matching the test badges, for exercising attendee-match and dynamic columns |
| `firestore.rules` | Firestore security rules — requires anonymous auth (see Security notes below); publish this in the Firebase console, don't leave the project on its default test-mode rules |
| `tests/` | Headless Playwright regression suite (`python3 run_tests.py` from inside `tests/`) with an in-memory Firestore stub — covers the v1.14.0 features plus save/edit/export regressions. It does not exercise the camera, barcode scanning or real iOS behavior; those still need a device check. |

## Setup

### 1. Create a Firebase project (free, ~5 minutes)

1. [console.firebase.google.com](https://console.firebase.google.com) → **Add project**.
2. **Build → Firestore Database → Create database.** Start in test mode (see
   [Security notes](#security-notes) below).
3. **Project settings → Your apps → Web (`</>`) → Register app.** Copy the `firebaseConfig`
   object it gives you.

### 2. Host the files

Needs to be served over `https://` — camera access won't work otherwise. Easiest no-computer
option:

1. Save all the repo's files to your device.
2. Create a GitHub repo, upload the files (**Add file → Upload files**, or
   `github.com/<user>/<repo>/upload/main` if the button's hard to find on mobile).
3. Repo **Settings → Pages** → Source: **Deploy from a branch**, Branch: **main**, folder:
   **/ (root)** → **Save**. Wait ~1 minute for a `https://<user>.github.io/<repo>/` URL.

(Firebase Hosting or Netlify work too, if you've got a CLI handy — same static files either way.)

### 3. Connect the app

Open the hosted URL. First run shows a **Connect Compass Leads** screen — paste in the
`firebaseConfig` from step 1. That's saved to that device's browser only; repeat per device, or
use the one-tap setup link below.

### 4. Optional: badge photo reading + web search

Setup tab → paste an [Anthropic API key](https://console.anthropic.com) (pay-as-you-go, separate
billing from any Claude.ai subscription). Enables "No QR — take photo" and the web-search
contact lookup. Skip it and both just fall back to manual entry.

### 5. Optional: one-tap link for the rest of the team

Setup tab → **Generate setup link** → send it privately (DM, not a public channel — it contains
your Firebase config and API key in plain text). Anyone who opens it is fully configured
automatically.

### 6. Required: enable anonymous auth and publish the security rules

Skipping this leaves the project on Firebase's default test-mode rules, which allow anyone on
the internet with your project ID to read/write your database, and which Firebase automatically
locks down (denying **all** requests, including the app's own) 30 days after project creation.

1. Firebase console → **Authentication** → **Sign-in method** tab → **Anonymous** → **Enable** →
   **Save**. (Nothing user-facing changes — the app signs in silently on connect, no login
   screen.)
2. Firebase console → **Firestore Database** → **Rules** tab → replace the contents with this
   repo's `firestore.rules` → **Publish**.
3. Reload the app on a device and confirm leads/attendees still load — if step 1 was skipped,
   every read/write will fail once the rules are published.

If you're re-securing a project that's already past its 30-day test-mode window and denying all
requests, do step 1 and step 2 in that order — signing in has to work before the rules can
require it.

### 7. Required for cross-event memory: Firestore indexes and a rules entry

The cross-event match runs a **collection-group query** on `leads`. Two things must be in place
for it to work; without them it fails silently (logged to the browser console as "Cross-event
lookup failed", never shown to the rep):

1. **Rules.** `firestore.rules` must include the recursive `match /{path=**}/leads/{leadId}`
   read rule (it does, as of v1.13.4 — publish the current file). A per-path rule on
   `events/{eventId}/leads/{leadId}` alone does **not** cover collection-group queries.
2. **Indexes with *collection group* scope.** Firestore does not create these automatically
   (only collection-scope indexes are automatic). Three are needed on `leads`:
   - single-field `emailLower` (collection group scope)
   - single-field `phoneNormalized` (collection group scope)
   - composite `name` (Ascending) + `company` (Ascending) (collection group scope)

   Easiest route: connect the app, scan or enter a lead that has an email, phone, and
   name+company, open the browser console, and follow the link Firestore prints in each
   "requires an index" error — it opens the console with the index pre-filled. Or create them by
   hand under Firebase console → **Firestore Database** → **Indexes** (Composite tab for the
   name+company one, Single field tab → **Add exemption** for the other two). Indexes take a
   minute or two to build.

See [Data model](#data-model-firestore) below.

## Data model (Firestore)

```
events/{eventId}                        { name, createdAt, archived, attendeeColumns: [{key,label}, ...],
                                            qualFields: [{id,label,type,options,required,archived}, ...] }
events/{eventId}/notes/{noteId}          { text, tag, author, createdAt }
events/{eventId}/leads/{leadId}          { name, company, title, email, phone, notes,
                                            emailLower, phoneNormalized,
                                            currentSoftware, reasonForEngagement, contactSource,
                                            source, matched, webSearchAttempted, scannedBy, savedAt,
                                            qual: { <questionId>: "answer" | ["answers"] } }
events/{eventId}/attendees/{attendeeId}  { firstName, lastName, company, email, phone, ...any
                                            custom columns from an uploaded CSV }
meta/shared                              { activeEventId }
meta/competitors                         { list: [...] }
meta/engagementReasons                   { list: [...] }
```

`archived` (boolean, added in v1.12.0) is a pure UI declutter flag, set on the event doc itself.
It has no effect on cross-event matching — an archived event's leads stay just as queryable by
the collection-group query described below as any active event's. An event with no `archived`
field (everything created before v1.12.0) is treated as active.

`meta/shared.activeEventId` is now only a **default** for a brand-new device that hasn't picked
an event yet — each phone tracks its own active event locally (in that device's browser
storage) once a rep makes a choice, and that choice sticks until they change it on their own
device. It doesn't get overridden by other reps switching events on their phones.

Attendee columns are file-driven: the four canonical fields (First Name, Last Name, Company,
Email, Phone) always exist; anything else in an uploaded CSV becomes its own column,
auto-registered on the event so every rep's table matches. Leads deliberately stay single-field
for name (a badge scan or photo read has no reliable way to split first/last).

`emailLower` (lowercased email) and `phoneNormalized` (digits-only, last 10) are derived,
write-time-only copies used exclusively for cross-event matching — never shown or exported, so
they can't be confused with the real `email`/`phone` fields a rep sees and edits. They're saved
starting in v1.11.0; leads captured before that don't have them and won't surface in a future
cross-event match (see [Known limitations](#known-limitations)).

Cross-event matching runs a Firestore **collection-group query** across every event's `leads`
subcollection at once, rather than a separate top-level "contacts" collection — no data
restructuring. Collection-group queries need their own rule (`match /{path=**}/leads/{leadId}`,
which requires `rules_version = '2'`) and collection-group-scoped indexes; the per-path rule on
`events/{eventId}/leads/{leadId}` does not cover them. See [Setup](#setup) step 7.

`qualFields` (v1.14.0) are the event's qualification questions. `type` is `single`, `multi`, `yesno`
or `text`. Ids are generated once and never reused, so renaming or archiving a question never
orphans the answers stored in `lead.qual`. Edits run inside a Firestore transaction.

`contactSource` on a lead is one of `badge`, `attendee-list`, `web-search`, or empty — mainly so
a web-found contact can be flagged for verification in the CSV export rather than treated as
confirmed.

`webSearchAttempted` is `true` once a web-contact search has actually completed for that lead —
found something or confirmed nothing there — so the edit screen can offer "search again" instead
of a fresh search. It's only set on a completed attempt, never on a failed one (bad key, no
connection), so an errored attempt still shows as unsearched.

## Versioning

`APP_VERSION` is a plain string constant near the top of the `<script>` block in `index.html`,
shown in the header (next to the rep's name) and at the bottom of the Setup tab. Bump it on every
change you ship, so anyone can glance at a device and tell whether it's running the latest file —
this matters more than usual here since there's no auto-update mechanism; someone has to
manually replace `index.html` on the host.

## Security notes

- **Firestore rules require anonymous auth.** The app calls
  `firebase.auth().signInAnonymously()` right after connecting — silent, no login
  screen, no prompt — and `firestore.rules` (in this repo) requires
  `request.auth != null` on every read/write. This isn't per-user data isolation
  (every signed-in device can read/write everything, matching the shared-team-data
  model above); it exists to stop the raw Firestore REST API from being wide open
  to anyone on the internet with the project ID, which is what Firebase's test-mode
  default allows and what triggers its 30-day auto-lockout warning. **You must
  enable the Anonymous sign-in provider** (Firebase console → Authentication →
  Sign-in method → Anonymous → Enable) and **publish `firestore.rules`**
  (Firestore Database → Rules → paste the file's contents → Publish) — see
  [Setup](#setup) step 6 below. Skipping either step means the app can't read or
  write data at all once you publish the rules.
- The Anthropic API key, Firebase config, and each device's active-event choice all live in that
  device's browser storage (`localStorage`) — clearing browsing data wipes them; re-connect via
  the setup link (bookmark it) rather than re-pasting from scratch, and re-pick the event from
  the Events tab.
- The one-tap setup link embeds both secrets in the URL itself. Share it privately; don't post it
  anywhere that gets logged or archived outside your control.
- **Cross-event memory widens what a routine lookup touches.** Before v1.11.0, a device only ever
  read the one event's data it was actively subscribed to. The cross-event match runs a query
  across *every* event's leads in the project on every single scan/save, not just the current
  one — so in practice (not just in theory) any connected device now regularly reads lead data,
  including notes, from events it was never switched to. This isn't a new hole in the trust
  model — the existing rules already allow any signed-in device to read any event's data on
  request — but it changes an occasional possibility into routine behavior. If that's a problem
  for how your team uses this (e.g. notes written assuming only that event's reps would see
  them), that's worth knowing before turning this on, not after.

## Changelog

- **v1.15.6** — Setup → Scan mode: auto-scan on/off
  - New: **a per-phone toggle to turn auto-scan off**, for venues whose badge QR codes are encrypted or
    read only by the venue's own scanner. Off = "photo mode": the live camera is released, the viewfinder
    and Stop-camera/Flashlight controls are hidden, nothing can open a lead by itself, and **Take photo**
    becomes a large full-width button (Enter manually and My card stay). The setting is remembered on the
    phone, survives a reload, and can be reversed from Setup or from the Photo mode panel. Default is on,
    so nothing changes for anyone who does not touch it.
- **v1.15.5** — attendee CSV accents
  - Fixed: **accented names in an uploaded attendee list showed as � (for example S�bastien
    Delisle-C��).** Excel's "CSV (Comma delimited)" saves in Windows-1252, but the importer read every
    file as UTF-8. The app now decodes the file bytes itself: UTF-16 (by its byte-order mark), then strict
    UTF-8 (BOM stripped), then Windows-1252. When it falls back, the upload toast says so. Lists
    already uploaded keep their broken characters (the original letters are not recoverable from
    them): remove the attendee list and upload the file again.
- **v1.15.4** — fixes from a pre-release QA pass
  - Fixed: **typing the same person in by hand twice no longer slips through.** Manual entries now get
    the duplicate check when you tap Save (same name, or same email as an existing lead), with
    "Edit that lead instead" or "Save as new lead". Scanned leads keep their existing banner.
  - Fixed: **Contact Source says "manual"** instead of "badge" for leads typed in by hand.
  - Fixed: **very long text no longer breaks the screen.** Name, company and title are capped at 120
    characters, email 254, phone 40, notes 2,000, event name 120. Long text that already exists wraps
    in the Leads list, and the save confirmation shortens long names.
  - Fixed: **screen readers now announce** save confirmations and errors (the toast is a live region).
  - Fixed: **the CSV now opens correctly in Excel** with accented names (UTF-8 byte-order mark added;
    Salesforce import is unaffected).
- **v1.15.3** — layout fixes from real-phone screenshots, plus deleting unused questions
  - Changed: **"+ Enter manually" now sits beside "No QR — take photo"** on the Scan screen, so it is
    reachable without scrolling. The old full-width button at the bottom is gone.
  - Added: **Delete a qualification question** (Events → Details). It checks the event's leads in
    Firestore first and refuses if any lead has answered it ("N leads have answered this question…
    Archive it instead"); otherwise it asks for confirmation and removes the question. The check and
    the delete are separate steps, so an answer saved by another rep in that same second could be
    orphaned — it stays on the lead but no longer appears in the form or CSV. Archive remains the
    safe choice for anything that might have answers.
  - Fixed: the **✕ remove button on the Attendees tab was cut in half** at the right edge (the actions
    column was too narrow for two buttons); the column is wider.
  - Changed: **event cards are laid out the same way** whether the event is active, inactive or
    archived: a three-across button grid on a phone (five-across on wider screens) instead of a ragged
    row with Delete orphaned on its own line.
  - Changed: **Upload CSV is one button.** The browser's unstyled "Choose File / No file chosen"
    control is hidden; the button opens the chooser.
  - Changed: **checkboxes and radios use the Catalis teal** (`#1F7A6F`), not the browser's default
    blue, and the **text-size slider** has a light track with a teal fill and a clear thumb (Android
    Chrome drew the unfilled part almost black).
  - Changed: the **"an iPhone on silent stays quiet" note** next to the beep setting only appears on an
    iPhone or iPad.
  - No data, rules or index changes.

- **v1.15.2** — hint text looks like hints
  - Changed: **placeholder (hint) text is dimmer** everywhere — `#8A9BAC` on white, `#AB827C` on a
    missing-field's pale-red background (was `#788B9E` / `#9C6760`) — so it can't be mistaken for typed
    text. This is a deliberate trade below the 4.5:1 WCAG text ratio (about 2.9:1 and 3:1); every field
    still has a visible label above it, and the CSS comment says not to go lighter.
  - Changed: **empty dropdowns look empty.** "— not specified —", "— not asked / not mentioned —",
    "— select —" (qualification questions) and "No tag" now show in the same dim italic until a value
    is chosen, then switch back to normal ink. Uses CSS `:has()` (Safari 15.4+, Chrome 105+); on older
    browsers the dropdown just stays dark as before.
  - Fixed: the **Company and Title hints were clipped** side by side on a phone ("County Probatio…").
    On screens up to 520px wide the two fields now stack, so each gets the full width; wider screens
    keep them side by side. Any hint that is still too long ends with an ellipsis instead of a
    half-cut letter.
  - Changed: the other hints that were clipped on a 360px phone were shortened (lead and attendee
    search, event search, new event name, new reason for engagement, qualification question label,
    and the saved-API-key hint). A test now checks every single-line hint on the main screens.
  - No data, rules or index changes.

- **v1.15.1** — event readout covers more of a big event
  - Changed: the readout now includes up to **100** lead notes (was 40). When more than 100 leads
    have notes, it sends the **most detailed (longest) notes first**, newest breaking ties, instead
    of whichever 40 came first, and tells the model how many of how many it is showing. Each note
    is cut to 400 characters. Counts and breakdowns still cover every lead.
  - Added: **free-text qualification answers** now go into the readout (up to 100 per question,
    longest first, each cut to 300 characters, with the lead's name and company). Single choice,
    multiple choice and Yes/No answers were already tallied. Emails and phone numbers are still
    never sent. The "What this readout was based on" section shows all of it.
  - No firestore.rules change and no new indexes.

- **v1.15.0** — phone ergonomics
  - Added: **Pinned Save lead bar** on the review/edit screen so Save stays reachable on long forms.
  - Changed: lead text fields no longer trigger the phone's name/address/card autofill suggestions
    (text inputs with `inputmode`, `autocomplete="off"`, unique names, password-manager ignore hints).
  - Added: **Torch (flashlight) button** in the scanner on devices that expose it (Android Chrome;
    iPhone Safari does not support it, so the button is hidden there).
  - Added: **Haptic + beep on a successful scan**, with Vibrate and Beep toggles in Setup → Scan
    feedback (default on). iPhone ignores vibration, and the silent switch mutes the beep.
  - Added: **Share sheet** for CSV export on phones (with a "Download the file instead" button) and a
    Share button on the event readout. Desktop keeps the plain download.

- **v1.14.5** — fixes from an independent QA pass
  - Fixed: **QR scanner console flood.** The regular qr-scanner build loads its decoding worker with a
    relative `import()` that fails in some browsers ("Failed to resolve module specifier
    ./qr-scanner-worker.min.js"), once per frame. The app now loads the **legacy build, which has the
    worker built in**, falls back to the regular build if that file is unreachable, and — as a last
    resort — probes the engine before using it and switches to a **ZXing backup decoder** (which
    reads QR as well as 1D barcodes) so the camera never floods the console or goes dark.
  - Added: **Setup → Scanner self-test.** Run it on the phone itself: checks https, camera access,
    the QR decoder, the backup decoder and the barcode decoder, says which decoder the camera will
    use, and has a Copy results button.
  - Fixed: **1D barcodes need two matching reads** before opening a lead (they could "read" noise in a
    busy camera frame and open a lead with source *QR / barcode scan*). QR codes are unaffected.
  - Added: **email and phone validation.** An invalid entry now shows a warning with *Fix it* or
    *Save anyway*, and an inline hint when you leave the field. A lead only counts as having contact
    info if its email or phone is valid, so the "missing contact" counts on Leads, Analytics and Team
    Activity no longer treat "abc" as a contact.
  - Fixed: **CSV export** neutralises spreadsheet formulas in every cell and header (values starting
    with `=`, `@`, tab, CR, or `+`/`-` that aren't phone numbers get a leading apostrophe), and an
    invalid email or phone is left out of the Email/Phone columns (Salesforce rejects malformed
    emails) and recorded in Description instead.
  - Fixed: the **AI readout guessed the year** (wrote 2025 for a 2026 event). The prompt now carries
    today's date, the event's creation date and the lead-capture window, and forbids unsupported
    years. A new **"What this readout was based on"** section under the readout shows exactly what
    was sent, so reps can check dates and counts (hidden when printing).
  - Fixed: the **Leads tab badge** is the number of leads saved for this event; the tab now says so on
    hover and to screen readers, and the badge is navy instead of alarm-red.
  - Changed: **contrast.** Primary buttons (Save lead, Unlock, Save attendee list…) are strong teal with
    white text instead of pale teal, and form-field borders are darker.
  - Not reproduced: "manual entry shows *QR / barcode scan*". The manual path labels correctly in the
    test suite; the barcode false-read above is the likely cause (a stray read opened the lead).
- **v1.14.4** — attendee titles come through; easier-to-grab scrollbar on desktop
  - Fixed: the green **add to leads** button on the Attendees tab left the lead's **Title** blank when
    the attendee file called that column anything other than "Title" (for example "Employment
    Title"). The app now finds the title column by its label — Title, Job Title, Employment Title,
    Position, Designation, Role or Job — and fills it. Labels that mean something else (Salutation
    Title, Prefix, Suffix) are skipped. It works on lists already imported; no re-upload is needed.
  - Fixed: the same title is now filled when a **scanned or manually entered** lead matches an
    attendee, and the match chip shows it. A title already read from the badge is never overwritten.
  - Changed: on a computer with a mouse or trackpad, scrollbars are wider, darker and highlight on
    hover (they were 6px, hard to grab against the window edge). Touch devices keep the slim bar.
- **v1.14.3** — any rep can edit any event note
  - Changed: event notes are team-editable. Any rep can edit any note (text and tag); an edit by
    someone other than the author shows "edited by <name>" with the time. Only the author can
    delete their own note. No rules change.
- **v1.14.2** — notes can be edited, alphabetical lists, tidier attendee buttons
  - Added: **edit an event note.** A rep can edit their own notes (text and tag) from Events →
    Details; edited notes show "edited" with the time. Other reps' notes stay read-only, same
    honor-system rule as delete.
  - Changed: **lists are alphabetical.** The Current software and Reason for engagement pick-lists
    (and their Setup manage lists), the attendee table (default: last name, then first name; a
    column-header sort still overrides it) and the Leads list (default: A–Z by last name). The Leads
    list has a per-device **Sort** control to switch back to *Newest first*. CSV export, analytics
    and the AI readout still use newest-first order. Fixed tail options in the software list
    ("Catalis (existing customer)", "Homegrown…", "Paper…", "Other…") stay at the bottom, and the
    Events list stays newest-first.
  - Changed: the bottom **Save attendee list** button only shows once the list has records, like
    Remove. The top Save stays so a first row can still be added to an empty list.
- **v1.14.1** — attendee list buttons at the top
  - Changed: **Save attendee list** and **Remove entire attendee list** now sit at the top of the
    Attendees tab (below the upload card). With a large list (850+ rows) they were only reachable
    after scrolling the whole table. A second Save button remains at the bottom.
  - Changed: web contact search failures now say why (HTTP status plus a hint) and are logged under
    Setup → API key; the retry button label matches what is missing.
- **v1.14.0** — event notes, per-event qualification questions, smarter contact lookup
  - **Republish `firestore.rules` BEFORE deploying this version.** It adds a rule for the new
    `events/{id}/notes` subcollection (the deny-all backstop blocks it otherwise) and a size cap
    on `qualFields`. No new indexes are needed.
  - Added: **Event notes.** Events tab → **Details** on any event. Short, tagged (Schedule / Venue /
    Setup / Staffing / Lesson learned), time-stamped, attributed notes — one document each, so two
    reps adding at once never overwrite each other. Any rep can edit a note; only its author can delete it. Notes
    are included in the AI event readout.
  - Added: **Per-event qualification questions.** Same Details screen. Single choice, multiple
    choice, Yes/No or free text; mark any as required; reorder, rename, edit choices, archive
    (answers are kept) and copy a set from a previous event. They appear on the lead form. If a
    required question is unanswered, the rep gets **Save anyway as incomplete** — required is a
    prompt, not a guarantee, and a phone still on an older version will save without answers. Leads
    show an **Incomplete** badge and the Leads header counts them. The CSV appends one column per
    question (plus *Qualification Complete* when any question is required); existing columns and
    their order are unchanged. The readout gets a per-question breakdown.
  - Changed: the **web contact search** now appears when *either* email or phone is missing (on new
    leads and when editing), and asks only for what's missing. It never overwrites a filled field.
- **v1.13.8** — iPhone repeatedly asked for the Firebase config (reported by a rep)
  - Added: **Or paste a setup link** on the connect screen. An iPhone home-screen app keeps its own
    storage, separate from Safari, so a setup link opened in Safari never reaches the installed
    app; the rep can now paste the link into the app itself. Setup links with the API key work too.
  - Fixed: if the app had a saved config but couldn't connect at launch (weak signal, Firebase
    hiccup), it showed the blank connect screen as if nothing was saved. It now pre-fills the saved
    config and says the connection is saved but unreachable, so a retry is one tap.
  - Added: the app asks the browser to keep its saved settings (`storage.persist()`), best effort.
- **v1.13.7** — remove an uploaded attendee list
  - Added: **Remove entire attendee list** button on the Attendees tab (shown only when a list
    exists). Until now the only way to undo a wrong upload was ✕ on every row, and CSV uploads *add*
    to whatever is already there. The button asks for confirmation (with the count and event name),
    then deletes every saved attendee row for that event for the whole team, drops any not-yet-saved
    rows, and resets the columns to the standard five so the next upload defines its own. It asks the
    server for the saved rows instead of trusting the phone's local copy, and deletes in batches under
    Firestore's 500-operation limit, so large lists work. Leads already captured never reference
    attendee rows, so they are unaffected. On failure nothing is lost on screen and the button
    re-enables.
- **v1.13.6** — AI failures now say why (reported by an iPhone user: "Could not read the badge")
  - Changed: every failure of badge/business-card photo reading used the same generic toast, and
    the real cause only went to a browser console that iPhones don't expose. The toast now names
    the cause: key rejected (401/403), rate-limited (429), Anthropic busy (5xx), photo not
    accepted (400/413), no connection, key with invalid characters, or "read the photo but found no
    contact details". Error toasts stay up longer (about 6 seconds).
  - Added: Setup → **Test key** button (a 1-token request) that proves the saved key, the phone's
    connection and the model name work without needing a badge, and a "Last AI problem on this
    phone" line under it that keeps the most recent failure (cleared by the next success).
  - Fixed: pasted keys with a trailing space, newline or smart-punctuation lookalike made `fetch()`
    throw before sending anything. Keys are now cleaned on save and again on use, and a key that
    doesn't start with `sk-ant-` gets a warning. The key field also turns off iOS autocorrect and
    autocapitalize.
  - Fixed: the photo reader required the model's reply to be bare JSON; it now takes the first
    `{...}` block, so a reply wrapped in a sentence or code fence still parses.
  - Fixed: if a photo couldn't be converted to JPEG and its original format isn't one the API
    accepts (for example HEIC), the app says so instead of sending it to be rejected.
- **v1.13.5** — barcode decoder rewrite and QR worker fix (both found from a real browser console)
  - Fixed: after v1.13.4 restored the `@zxing/library` script, barcode reading still reported
    "unavailable". The console showed the library loaded but the reader method the app called
    (`decodeOnceFromVideoElement` on `BrowserMultiFormatReader`) wasn't present in that build.
    Barcode decoding now uses the library's core classes directly (`MultiFormatReader` reading a
    canvas snapshot of the camera frame, 1D formats only, `TRY_HARDER` on), checked by export name
    so any future failure says exactly what's missing. Not camera-tested in the sandbox it was
    written in — verify on a real device with Code128 and EAN-13 (`compass-leads-test-barcodes.pdf`).
  - Fixed: the same console showed `qr-scanner` throwing "Failed to resolve module specifier
    './qr-scanner-worker.min.js'" about five times a second. The CDN build loads its decoding
    worker with a relative `import()`, which fails when the library itself comes from a CDN.
    Browsers with a native `BarcodeDetector` (Chrome on Android) skip the worker and never hit
    it; desktop Chrome and iOS Safari do, so QR scanning was likely broken there. `QrScanner.WORKER_PATH`
    now points at the same version's worker on jsDelivr. Also not testable in the sandbox — verify
    QR scanning on desktop Chrome and on an iPhone.
  - Changed: added the standard `mobile-web-app-capable` meta tag alongside the Apple one
    (Chrome logs a deprecation warning without it).
- **v1.13.4** — barcode fix, navigation fix, attendee search, handoff cleanup
  - Fixed: 1D barcode scanning never worked in production. The `@zxing/library` script tag
    (introduced in v1.11.3) had a corrupted URL — the version segment had been replaced by the
    literal text `[email protected]`, which is what Cloudflare's email obfuscation substitutes
    for `library@x.y.z` when copied from a rendered page. The script silently failed to load, and
    the app's defensive fallback hid it. Now pinned to
    `https://unpkg.com/@zxing/library@0.21.3/umd/index.min.js`. Verify on a real device with a
    Code128/EAN badge after deploying — it could not be camera-tested in the sandbox it was fixed in.
  - Added: when the barcode library fails to load or its API doesn't match, the scan screen now
    says "barcode reading unavailable" and the console logs the reason, instead of failing silently.
  - Fixed: Back/Cancel/Save on the lead edit screen always returned to Scan. It now returns to
    wherever the rep came from — Leads when editing a lead, Attendees when adding from the
    attendee list, Scan otherwise.
  - Added: attendee search box above the attendee table — filters by name or company as you
    type, any word order, with a "Showing X of Y" count. "+ Add row" clears the filter so the
    new blank row is visible; switching events clears it too.
  - Changed: the Anthropic model name now lives in one constant (`ANTHROPIC_MODEL`) instead of
    three hardcoded copies.
  - Docs: corrected the library name in "How it's built", added `ROADMAP.md`, fixed literal
    `\uXXXX` escape text that had leaked into older changelog entries, and corrected Setup step 7
    and the Data model note about cross-event matching (it needs a `/{path=**}/leads/{leadId}`
    rule and collection-group-scoped indexes — see below).
- **v1.13.3** — proactive UX pass (same failure class as v1.13.2, found by re-checking the rest of
  the app for the same patterns rather than waiting to hear about them from the field)
  - Fixed: Setup → "Your contact card" had the exact placeholder-vs-real-data ambiguity v1.13.2
    fixed on the lead-edit screen, just never updated there — a rep who saved only their title
    would see it sitting next to two placeholder hints with nothing to tell them apart. Blank
    fields on an already-saved card now show nothing, same as a saved lead.
  - Fixed: the placeholder colors introduced in v1.13.2 measured ~2.4:1 contrast against white
    (and the missing-field pink) — below WCAG's 3:1 floor for legible text, risking illegible-
    in-bright-booth-light irony for text whose job is to be read as a hint. Darkened both
    (~3.5:1/4:1) while keeping them clearly lighter than real entered text (~15:1).
  - Fixed: "📇 My card — show to attendee" wrapped to two lines with the icon floating oddly at
    160% text scale — the app's own maximum, intended for booth readability. Shortened to
    "📇 My card" (the modal itself still explains what it's for).
  - Fixed: the attendee-table column resize handle had a 9px touch target, well under the ~44px
    comfortable minimum, making it fiddly to grab by finger. Widened the invisible hit area to
    22px without moving the visible divider line.
- **v1.13.2**
  - Fixed: placeholder example text (e.g. "Jordan Rivera", "name@agency.gov") was barely
    distinguishable from real entered text at a glance — especially inside the Email/Phone fields'
    red "missing contact info" highlight, which lightened the background enough to wash out the
    default gray. Placeholder text is now a distinctly lighter gray AND italic, so it reads as a
    sample on sight even for someone relying on contrast alone.
  - Changed: that placeholder hint text only makes sense on a brand-new, not-yet-saved capture.
    Editing an EXISTING saved lead now shows a truly blank field — no hint text — when a field has
    no data, removing any ambiguity about whether something was actually entered.
- **v1.13.1**
  - Fixed: "No QR — take photo" was uploading the raw, full-resolution camera photo (typically
    several MB) to the Anthropic API with no resizing or compression. On good venue wifi this was
    barely noticeable; on bad wifi/cellular it was the entire 15-20+ second wait reps were
    reporting as "stuck." Photos are now resized client-side (canvas, capped at 1400px on the
    long edge, JPEG quality 0.82) before upload — a 6MB test photo came out to roughly 140KB, a
    ~97% reduction, with no meaningful loss in OCR accuracy for badge/card text. Falls back to
    the original uncompressed file if resizing itself fails for any reason (corrupt file, unusual
    format), so a capture is never lost over this.
- **v1.13.0**
  - Added: "🎯 Submit a MIC opportunity" button on the Scan tab, linking directly to the team's
    existing Microsoft Forms/SharePoint MIC submission form. Reps already submit MIC items that
    way — this backlog item turned out to need only a link, not a built tool, once that was
    confirmed.
- **v1.12.0**
  - Added: a PIN (SHA-256 hashed on-device — the plaintext is never stored) now optionally gates
    the Firebase config and Anthropic API key cards under Setup, so they can't be changed by
    accident at a shared booth device. This is a light deterrent against fumbling, not real
    security — it's a client-side check in a single-file app, fully bypassable by anyone with dev
    tools, and it does nothing to protect the credentials themselves once they're set. The
    competitor/reason lists are unaffected and stay open to the whole team either way.
  - Added: "📇 My card" on the Scan tab — generates a QR-encoded vCard from a new "Your contact
    card" section under Setup (title, company, email, phone; name comes from "Signed in as"), so
    a rep can hand their own info back to an attendee the same visual way they just scanned
    theirs. Sequential, not simultaneous — iOS Safari has no Web NFC write support, so a real
    tap-together exchange isn't possible cross-platform; this is the practical substitute. New
    dependency: `qrcodejs` (davidshimjs, cdnjs, pinned to 1.0.0) for generation — separate from the
    ZXing/qr-scanner libraries already in use for decoding. Loaded defensively; if the CDN is
    unreachable, the modal falls back to plain text instead of failing silently.
  - Added: "Leads by company" on the full analytics screen — the top 10 companies by lead count,
    each with its own top Reason for Engagement and top Current Software, so "what does Tyler
    Technologies specifically care about" has a direct answer instead of only ever seeing reason
    and software tallied across every company at once.
  - Added: "📝 Generate event readout" on the Leads tab — sends an aggregated summary of the
    current event's leads (top companies, reason/software breakdowns, and up to 40 leads' notes —
    not a full PII dump) to Claude via the same Anthropic API key already used for photo OCR, and
    renders a plain-text executive one-sheet (Overview / Key Takeaways / Notable Conversations /
    Competitive Signals / Recommended Follow-ups) with Copy and Print/Save-PDF actions.
  - Added: events can now be archived (a button per active event on the Events tab) to keep a
    long-running booth's event list from growing forever. Archiving is UI-only — an archived
    event's leads stay fully queryable by cross-event matching, exactly like an active event's.
    Archived events collapse behind an "Archived events (N)" toggle; a new search box above the
    Events list searches both active and archived events by name and auto-expands the archived
    section if a match is only found there.
  - Fixed (found during an audit pass): several `JSON.parse(localStorage.getItem(...))` calls had
    no error handling — a single corrupted localStorage value (hand-edited, truncated by a
    storage-quota hiccup, or left over from a much older version) could throw before the app ever
    rendered anything, taking the whole page down to a permanent blank screen over one bad key.
    Added a `safeJSONParse` helper used everywhere this pattern appears, with a same-effect
    fallback in each case (e.g. a corrupted saved Firebase config now just re-shows the normal
    "connect" gate instead of hanging silently).
  - Fixed (found during the same pass): the rep's own vCard (for "My card" above) now escapes
    commas, semicolons, backslashes, and stray newlines per the vCard 3.0 spec, so a card field
    containing one of those characters can't produce a malformed or misread vCard.
- **v1.11.3**
  - Fixed: barcode scanning did nothing at all — no error, no status change, camera just sat
    there. Root cause was two-fold. First, the barcode library loaded was `@zxing/browser`, a thin
    wrapper that has an undeclared runtime dependency on a separate package (`@zxing/library`) which
    was never loaded — a documented failure mode (zxing-js/browser issue #55) where
    `BrowserMultiFormatReader` silently stops working. Switched the CDN script to `@zxing/library`
    directly, which is self-contained. Second, even once loading correctly, 1D formats (Code128,
    EAN, UPC, etc.) aren't reliably attempted without being explicitly requested — added format
    hints (`DecodeHintType.POSSIBLE_FORMATS`) listing every format this app advertises support for,
    rather than relying on the reader's default behavior. QR scanning (handled by a separate
    decoder) was unaffected throughout.
- **v1.11.2**
  - Added: since pipe-delimited badge parsing (v1.11.1) can only place email/phone with certainty —
    name/title/company are a positional guess based on one observed badge layout, and a different
    vendor's field order would scramble them — the review screen now shows the raw badge pieces as
    tappable chips ("Name/title/company guessed from badge order — tap a piece below if something
    landed in the wrong field"). Tapping a chip opens a small Name / Title / Company picker that
    drops that piece into the chosen field in one tap. Only appears for pipe-delimited QR scans;
    JSON, vCard, photo, and manual entry are unaffected.
- **v1.11.1**
  - Fixed: QR codes weren't populating any fields on scan if the badge encoded a plain pipe-delimited
    string (e.g. `Name | Title | Company | Email | Phone`) rather than JSON or a vCard — the only two
    formats the parser previously recognized. Everything else fell through to a blank record, which
    looked like a broken save (Save button just bounced you back to the name field). Added a third
    parser branch: splits on `|`, finds the email/phone fields by pattern, and maps the rest to
    name/title/company by position. JSON and vCard QR codes are unaffected.
- **v1.11.0**
  - Added: 1D barcode decoding (Code128/39, EAN, UPC, ITF, Codabar) — runs alongside the existing
    QR decoder against the same live camera view, so badges with only a barcode no longer fall
    back to photo/manual entry. On-screen instructions only claim barcode support once it's
    confirmed active, never unconditionally
  - Added: business card photo reading — the existing "No QR — take photo" flow now recognizes
    business cards as well as badges; same button, Claude decides which one it's looking at
  - Added: cross-event relationship memory — the review screen now surfaces a prior encounter
    with this person from a *different* past event (email/phone match shown as certain,
    name+company shown as "verify"), with a visible "Checking past events…" indicator so a slow
    connection doesn't make the check silently disappear before it has a chance to complete.
    Requires one Firestore composite index for the name+company match — see Setup step 7. Only
    matches leads captured from this version onward (see Known limitations)
- **v1.10.0**
  - Added: `firestore.rules`, requiring anonymous auth on every read/write, plus a silent
    `signInAnonymously()` call in the app's Firebase connect flow — replaces Firebase's default
    test-mode rules (open to anyone on the internet with the project ID, and set to deny all
    requests 30 days after project creation). See README → Security notes and Setup step 6;
    **enabling Anonymous auth and publishing the rules is a required manual step in the Firebase
    console**, not something this file change does on its own
- **v1.9.1**
  - Fixed: iPhone reps having to re-allow the camera on nearly every scan — after each capture the
    app was fully stopping and destroying the camera stream (`stop()` + `destroy()`), so getting
    back to scanning required a brand-new `getUserMedia()` call every time. iOS Safari (especially
    for a home-screen-installed PWA) is far more likely to re-prompt on each fresh call than
    desktop Chrome is. Internal navigation (opening the review screen, switching tabs away from
    Scan) now pauses the stream instead of releasing it, so it resumes without a new permission
    check; tapping "Stop camera" still fully releases it, since that's a deliberate action
- **v1.9.0**
  - Changed: text size in Setup is now a slider (100%–160%) instead of an on/off checkbox, so
    reps can pick their own comfortable size rather than one fixed "larger" preset
  - Changed: text size now defaults to 120% (larger) on a fresh device instead of defaulting off;
    a device that already had the old checkbox turned off keeps its normal size instead of
    jumping up
- **v1.8.0**
  - Added: resizable attendee-table columns — drag a column header's edge to widen/narrow it,
    remembered per column on that device
  - Changed: Setup → Help is now a collapsed "What do you need help with?" menu that expands to
    show the full topic list, instead of listing every topic on the screen right away
  - Changed: the attendee table's Name columns no longer use a fixed 72px width; they size like
    any other column and can be resized like one, on phone and desktop alike (the phone-width
    freeze-in-place behavior is unchanged — only the sizing was)
- **v1.7.0**
  - Fixed: the frozen Name columns in the attendee table no longer stay cramped at a fixed 72px
    on tablet/desktop-width screens — above roughly 700px wide, Name unfreezes and sizes like any
    other column, since there's room to show every column at once and the phone-sized freeze was
    only needed for the narrow-swipe layout
  - Added: click-to-sort on the attendee table — tap a column header to sort by it, tap again to
    reverse; the chosen column/direction is remembered on that device for next time
  - Changed: consolidated Help down to a single entry point — removed the inline "?" tips that
    were scattered next to individual controls throughout the app (event switcher, photo reading,
    sync dot, lead badges, CSV export, attendee matching, duplicate warnings, web search,
    current-software field, team activity, prize winner, event analytics); Setup → Help now lists
    all of them in one place
- **v1.6.0**
  - Fixed: attendee table sizing on phone — Name now freezes on the left and row actions freeze
    on the right, so only the middle columns scroll
  - Added: quick "add to leads" action on each attendee row, prefilling the same review screen
    a badge scan would use
  - Added: a dedicated event analytics screen (current event only) with bar-chart breakdowns of
    Reason for Engagement and Current Software, plus totals and leads-by-rep
- **v1.5.0**
  - Fixed: web contact search no longer gets stuck on "Searching the web…" when it finds
    nothing, and the "already searched" marker now actually shows up
  - Fixed: the Events tab "Active" badge / "Make active" button now updates immediately when
    you switch events (previously only the header pill updated)
  - Added: one-tap contact links (email/call/text) on the prize-winner screen and the lead list
- **v1.4.0**
  - Fixed: the rep's name now displays in "Signed in as" on repeat visits (previously it only
    painted on first-time setup, even though the name was already being used correctly under the
    hood for lead attribution)
  - Added: web-search-attempted tracking on leads (see Data model above)
  - Added: Team activity card on the Leads tab (totals + per-rep leaderboard)
  - Added: prize-winner picker on the Leads tab
  - Added: larger-text display option in Setup
- **v1.3.0**
  - Added: per-device active event switching — each phone now stays on whichever event it picks
    until that rep changes it, instead of one global active event shared by the whole team
  - Added: in-app Help — a dedicated Help section in Setup, plus inline "?" tips on ~9 controls
- **v1.0.2** — last version tracked before this changelog started; see the rest of this README
  for the feature set as of that release

## Known limitations

- 1D barcode decoding depends on a third-party CDN script (`@zxing/library`) loading
  successfully; if it doesn't (network policy, ad-blocker, offline install), the app falls back
  to QR + photo/manual entry. Since v1.13.4 the scan screen says "barcode reading unavailable"
  in that case and the console logs the reason. The scripts load from public CDNs at runtime
  with no integrity hashes (see `ROADMAP.md`, platform hardening).
- Cross-event relationship memory only matches leads saved from v1.11.0 onward — `emailLower`
  and `phoneNormalized` aren't retroactively added to leads captured before that, so a real past
  encounter from an older event won't surface until that person is captured again after this
  update. There's also no bulk backfill tool for existing data.
- Splitting a single "Name" column (when a CSV has no separate First/Last columns) is a
  last-word-is-last-name guess — compound last names will split wrong.
- No offline support. Every screen assumes live connectivity to Firestore and, if used, the
  Anthropic API. The included service worker exists only to make the app installable; it does
  not cache anything.
- Photo-based badge reading, the web-search lookup, and the event readout (v1.12.0) all require
  the person using that device to have entered their own Anthropic API key under Setup.
- The Setup PIN (v1.12.0) is a light deterrent against accidental edits at a shared device, not
  real access control — it's a client-side check in a single HTML file, so anyone who opens dev
  tools (or just reads the source) can bypass it. It protects against fumbling, not a
  determined person.
- The event readout (v1.12.0) sends an aggregated summary of the current event's leads —
  company/reason/software breakdowns plus up to 100 leads' notes (name, company, and the note
  text; the most detailed notes are chosen first) and the free-text qualification answers
  (up to 100 per question, name and company with each) — to the Anthropic API to generate the write-up. It does not send every lead's full
  contact info, but it isn't a fully anonymized aggregate either; anyone comfortable with the
  existing photo-OCR feature sending badge photos to the same API should find this consistent
  with that.
