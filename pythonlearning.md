# InspectKit

A single-file, offline inspection toolkit for LEW site work (Singapore town council switchrooms).
Everything — the app, the jsPDF engine, the town council list and the Mak Registry — lives inside
one `InspectKit.html`. No server, no account, no subscription, no internet needed on site.

- **File:** `InspectKit.html` (~1.1 MB)
- **Version:** 2.7.4
- **Engine:** plain HTML + CSS + JavaScript, jsPDF 2.5.1 inlined
- **Storage:** browser `localStorage` + IndexedDB, on the device only

---

## 1. Getting started

1. Copy `InspectKit.html` to the device (phone, tablet, laptop).
2. Open it with a browser:
   - **Windows / Android:** double-tap the file, or open it from the browser's *Open file* menu. Works from `file://`.
   - **iPhone / iPad:** Safari will not open local `file://` pages. Use the **Files** app → share → open in a browser that supports local files, or host the file somewhere.
   - **Use a real browser, not an app's built-in web viewer.** Some in-app WebViews (for example a chat app's internal browser) do not wire up the file picker and strip the camera API: the Camera / Gallery buttons render fine but do nothing. Open the saved HTML in **Chrome, Samsung Internet or Edge** directly. This cannot be fixed from the HTML side.
3. Sign in with the built-in accounts:

   | User | PIN | Role |
   |---|---|---|
   | `Admin` | `1234` | Admin |
   | `Staff 1` | `1111` | User |

   Change the PIN under **Profile → Update Profile**. Only Admin can delete records.

---

## 2. First run

The database builds itself on first open, no import step:

- **21 town councils** with their site addresses.
- **9,536 buildings** from the Mak Registry (7,610 active, 1,926 inactive), each with block, address, council, licence number and active flag.

If a device is on an older data version, opening the file upgrades it automatically. `Install town council list` under Profile re-runs the seed safely (it updates, never duplicates).

---

## 3. Modules

### Home

| Tile | Status |
|---|---|
| Inspection E1R1 | Built |
| Handover | Built |
| Rectification | Built |
| Special Project | Built (2.6.0) |
| Servicing EMA | Built |

### Form List

| Tile | Status |
|---|---|
| PTW | Built |
| PTW Servicing | Built (2.7.0) |
| SOTO | Built (2.7.0) |

### Inspection E1R1

The full EI(R1) checklist: 6 sections, 48 items, each marked ✓ / ✗ / NA, each able to carry photos with remarks.
Photo remarks have a preset library (PRESETS) of standard LEW wording, grouped by equipment type — tap **Presets** on a photo, then search a word or pick a category, and the line is appended to the remark instead of typed.
The same **Presets** button sits on the photo remark in Rectification and on each Servicing EMA row, so all three modules share one library.

- Pick a town council first, then the block; name, address and licence fill in automatically.
- Header block: particulars, plus signature capture for the LEW and the licence representative.
- Saves as a draft continuously; **Create PDF & submit** produces the report and stores a copy.

### Rectification

The LEW Attendance Report (the "output" format: attendance header, site detailed report, countermeasures table, two signatures, site photos page).

- Reference number continues automatically from the highest one on the device (`INP##########`).
- Town council → block drop-down fills `Location (Outage)` and `Town Address` (all addresses for that council, comma separated).
- Countermeasures: add as many rows as needed, auto-numbered S/N.
- Photos: multiple at once. Each one carries a **Stage** (Before / During / After), a caption, a remark, and an optional **Timestamp** that is printed in white on the bottom-right corner of the photo.
- **Report logo:** upload your own logo at the bottom of the Rectification screen. It replaces the built-in YL mark on every PDF made on that device; "Use the built-in logo" puts it back. The logo is stored per device, not inside the file.
- The date/time fields default to "now" so you only correct what is different.

### Handover

Handover of Blocks. It reuses an existing **E1R1 draft** — photos and remarks come across, grouped by item number (e.g. `2.6 Not use as storage`, `3.2.1 Single-line diagram`), so nothing is retyped.

Create the handover **before** submitting the E1R1 report: submitting clears the draft that the handover reads from.

### PTW (Form List)

Permit To Work with a simple issue → complete → cancel life cycle, four sections plus two signatures, printable A4 PDF.

### Special Project

The PROJECT SITE REPORT: header, three particulars, a one-field report summary (**Subject** only), a rectification table, a two-signature sign-off and site photo pages. Letter paper, same as the paper form.

- Header line under the logo is a field, not a constant — edit it once in your first report and it stays with that report's draft.
- **Upload logo** sits right under the header: pick a PNG/JPG and it replaces the mark on the report (and on every other module's PDF on this device). **Use built-in logo** puts the YL mark back.
- `Date/Time` is a date plus a time field and prints as `12/08/2025 10:05 AM`.
- Rectifications: one row per line, S/N auto-numbered; **+ Add row** adds another.
- Photos: caption prints above the photo, remark under it — two per row, four per page.
- Shares the `INP##########` series with the other three report modules.

### Servicing EMA

The switchroom servicing and BI tightening report (12 fixed items). Tick ✓ / ✗ for items 1–5 and 9–12, Y / N for items 6–8; **See Attached** is a one-tap remark for the usual photo-backed items.

- Town council fills `Name of Installation`; the block picker fills `Address of Installation` (append the postal code by hand if you want it).
- Attach a photo to a row and the Remarks column prints **See Attached**; the wording you typed for that row moves down to the **Remark** line under its photos, so nothing is repeated twice and nothing is lost.
- Items 6–8 print as `Y / N` with the chosen answer circled, the same way the paper form is filled in; the app shows Y and N as round buttons to match.
- Photos are filed **under the checklist item** they belong to, and print as `2 Tighten all screws for MCCB…` with their own remark, two per row, four per page.
- Shares the `INP##########` series with E1R1 and Rectification, so no two modules issue the same reference number.
- The LEW signature is captured on screen and reused on the next report.

### PTW Servicing

The same four-section PTW, plus a **Tool Box Meeting** page. It keeps its own list — permits issued here do not appear under *PTW* and the other way round — but both share the same `PTW-<year>-####` numbering.

- Create the permit exactly as a normal PTW: block, address, isolated at, LEW and receiver signatures.
- On the permit screen tap **Edit tool box meeting**: Ref (default `SERVICING WORKS`), date and time, feedback from the worker, the 18 subjects (tap to tick), the person who conducted it, and the workers who attended with their IC numbers and signatures.
- **Download PDF** prints page 1 = the four PTW sections, page 2 = the Tool Box Meeting, in the paper layout.

### SOTO

Statement of Turn On of electricity (E(EI)Reg5(4)): supply to, address of installation, installation licence no., the energised date and time, then four signature blocks — person responsible, LEW requesting, LEW responsible for operation, and the applicant.

- Section 2 and 3 each have a **Copy** button, because the same LEW usually signs two of the blocks.
- Each block captures a signature on screen; `Date` prints under each licence number.
- **Create PDF** saves the statement on the device and downloads it as `SOTO - <applicant> - <yyyymmdd>.pdf`.

---

## 4. Where your data lives

| What | Where |
|---|---|
| Lists, users, report index, PTW records | `localStorage` key `ik_db_v2` |
| Drafts (E1R1 and Rectification) | IndexedDB `inspectkit` v2, store `draft` |
| Generated PDFs | IndexedDB `inspectkit` v2, store `pdf` |
| Last used LEW name / licence / signature | `localStorage` key `ik_lew` |
| Uploaded report logo (+ its pixel size) | `localStorage` keys `ik_logo`, `ik_logo_wh` |
| Signed-in user | `localStorage` key `ik_u` |

**Nothing leaves the device.** Each browser profile has its own copy; two phones do not share data.

### Moving to another phone, or as a backup

**Profile → Export backup** writes `InspectKit_backup_YYYY-MM-DD.json` (all lists plus the report index). **Restore from backup** replaces local data with that file — confirm before doing it on a device that already has work on it.

Note what the JSON does **not** contain: photos, drafts and the PDF files themselves. Export the PDFs you need to keep before wiping a device.

---

## 5. File naming

| Report | Pattern | Example |
|---|---|---|
| E1R1 | `Inspection Report - <reference>.pdf` | `Inspection Report - INP0000080785.pdf` |
| Rectification | `Inspection Report - <reference>.pdf` | `Inspection Report - INP0000054251.pdf` |
| Servicing EMA | `Inspection Report - <reference>.pdf` | `Inspection Report - INP0000080784.pdf` |
| Handover | `Handover_<location>_<date>.pdf` | `Handover_Blk_19_Upper_Boon_Keng_Road_2026-12-06.pdf` |
| PTW | `<PTW no>_<address>.pdf` | `PTW-2026-0001_Blk_154_Rivervale_Crescent.pdf` |

Non-alphanumeric characters become underscores, so the names stay safe on Windows, Android and iOS.

E1R1, Rectification and Servicing EMA share **one** running number `INP##########`, so no two reports can take the same reference. The number is reserved when a draft is created, printed as `Ref:` at the top right of the PDF, and shown next to every draft and submitted report in the list. To move the sequence forward (for example after the old system's last report), change `const REF_FLOOR = 80784;` — the next report takes `REF_FLOOR + 1`.

---

## 6. Customising

Open the file in any text editor (Notepad works; VS Code is easier). Save, then press **Ctrl + Shift + R** in the browser — a normal reload may serve the cached copy.

Useful anchors:

| What | Where to look |
|---|---|
| Version string | `const VERSION = '2.7.4';` |
| Checklist items | `const ITEMS = [...]` — 48 rows of `['code','label']` |
| Preset remarks | `const PRESETS = {...}` — grouped by equipment type |
| Town councils | `const SEED_TCS = [...]` |
| Building registry | `const MAK_RAW = [...]` — `block\|address\|council\|licence\|active` |
| Report title rule | `buildHandover()`, the `TWW` / `TWH` constants |
| E1R1 box marks (tick / cross) | `buildPdf()`, the `d.rect(150, y - 3.3, 16, 4.1)` block |

### The title rule, as a worked example

```
TB(); d.setFontSize(13); d.setCharSpace(0.5);
const HT = 'HANDOVER OF BLOCKS';
const TWW = 63.4;   /* printed width of the title, mm */
const TWH = 3;      /* how far the line runs past each end, mm */
d.text(HT, 105 - TWW / 2, 40, { align: 'left' });
d.setCharSpace(0);
d.setDrawColor(0); d.setLineWidth(0.35);
d.line(105 - TWW / 2 - TWH, 41.6, 105 + TWW / 2 + TWH, 41.6);
```

- `TWH` — line overhang at each end. `0` = exactly as wide as the text, `5` = noticeably wider.
- `41.6` — the line's height, mm from the top of the page. Smaller moves it up.
- `0.35` — line thickness in mm.
- `13` — font size. If you change it, `TWW` must be re-measured, or the line and the text will not match.

**Do not** replace the last line with fixed coordinates such as `d.line(60, 41.6, 150, 41.6)`. That detaches the line width from the text and it will look wrong at another title or font size. `d.getTextWidth()` cannot be trusted here either — it ignores letter spacing, which is why the width is a measured constant.

Every PDF dimension in this file is in millimetres on A4 (210 × 297).

### The tick and the cross

The E1R1 checklist cannot print a `✓` or `✗` glyph — the built-in font only carries the standard Western character set, and a missing glyph breaks the page. So both marks are drawn as two straight lines inside the answer box:

```
d.setLineWidth(0.35); d.rect(150, y - 3.3, 16, 4.1);      /* the answer box */

/* acceptable: ✓ */
d.setLineWidth(0.55);
d.line(156.1, y - 1.6, 157.3, y - 0.55);
d.line(157.3, y - 0.55, 159.7, y - 2.95);

/* failed: ✗ */
d.setLineWidth(0.55);
d.line(156.4, y - 3.05, 159.6, y - 0.35);
d.line(159.6, y - 3.05, 156.4, y - 0.35);
```

- `y` is the text line the mark belongs to, so every offset is measured up from that line.
- `0.55` — stroke thickness. Raise it and the mark looks bolder; the box itself uses `0.35`.
- **Box height vs row pitch.** The rows advance `y += 5.4` mm, and the box is only 4.1 mm tall, which leaves about 1.3 mm of air between neighbouring boxes. If you enlarge the box (or the mark), keep at least 1 mm of gap: `box height ≤ 4.4`, otherwise the 0.35 mm borders of two rows touch and the boxes look like one continuous ladder.
- The box is drawn from its **top** edge: `rect(150, y - 3.3, 16, 4.1)` means 3.3 mm above the text line, 16 mm wide, 4.1 mm tall. Change the height and the bottom edge moves with it.
- To shift a mark left or right, change the two x values together by the same amount. The centre of both marks is `x = 158`, the centre of the box.
- To make a mark bigger, move the points apart symmetrically around that centre, and keep both lines within the box: `x = 150 … 166`, `y - 3.3 … y + 0.8`.
- `NA` is still text (`helvetica bold`, 8 pt, centred on `x = 158`); there is nothing to draw. If you change the box height, shift its baseline (`y - 0.2`) by the same amount as the marks.

---

## 7. Limits worth knowing

- **No sync.** No cloud, no shared database. Handovers between staff happen by exporting PDFs.
- **One browser, one data set.** Chrome and Edge on the same PC keep separate databases.
- **Photo compression** keeps the longest side at 1000 px, JPEG quality 0.68. That is what keeps a photo report around 300 KB instead of several MB.
- **iOS Safari** cannot open `file://` pages. Android Chrome can.
- **Submitted reports keep the PDF only** — the filled-in form is gone, so an amendment means creating a new report.
- **Storage ceiling** is the browser's (usually a few GB). Profile shows current usage.

---

## 8. Troubleshooting

| Symptom | Fix |
|---|---|
| Edits to the file do not appear | Ctrl + Shift + R to bypass the cache |
| "Draft backup failed: browser storage is full" | Export and delete old PDFs, or clear site data after exporting a backup |
| PDF engine not available | The jsPDF block was damaged while editing — restore from a backup copy of the file |
| Photos missing after moving device | Photos live in IndexedDB and are not part of the JSON backup; only copied PDFs carry them |
| Wrong data after restoring a backup | Restore replaces everything. Keep the previous JSON until the new one is verified |
| Camera / Gallery button shows but nothing opens | Since 2.7.4 the input is `hidden` and opened by its label; if it still stays closed in an app WebView that blocks file choosing (and may strip the camera API), save the HTML to the device and open it in Chrome / Samsung Internet / Edge directly; the in-app viewer cannot be bypassed from the HTML. `file-test.html` in this folder isolates the four picker paths for diagnosis |

Keep a copy of a working `InspectKit.html` before editing it. The current folder also holds `InspectKit1.html`, an earlier copy.

---

## 9. Version history

| Version | Change |
|---|---|
| 2.7.4 | Photo / logo file inputs reverted to the `hidden` attribute with native `<label>` activation. The 2.7.2 off-screen style (opacity 0 + clip + `pointer-events:none`) plus `preventDefault()` stopped the label from opening the picker in the in-app WebView: ✓ / ✗ / NA taps worked, but Camera / Gallery stayed closed. `input.click()` is now kept only as a guarded fallback, and the label's own activation is no longer suppressed |
| 2.7.3 | Mak Registry refreshed from the latest master workbook: 9,536 buildings (7,610 active, 1,926 inactive). Added 120 buildings, one existing site decommissioned (licence cleared, marked inactive); blank licence cells in the workbook are stored as empty (the `NA` placeholder is not carried into a report). Data version bumped to 2.3 so existing installs re-seed the building list on next open |
| 2.7.2 | Robustness: file inputs are kept rendered off-screen and activated explicitly via `input.click()` instead of relying on label-only activation. Note: on a Samsung A34 the built-in app WebView was the real blocker — it did not implement the file chooser and exposed no `mediaDevices`; opening the saved HTML in Chrome / Samsung Internet works. `file-test.html` diagnoses A native input / B label-hidden / C JS-activated / D getUserMedia |
| 2.7.1 | Every photo entry (E1R1, Rectification, Servicing EMA, Special Project) now splits into **Camera** (opens the device camera directly, rear camera) and **Gallery** (pick existing photos, multiple). Same compression, remarks and PDF output as before |
| 2.7.0 | Form List: **PTW Servicing** (four PTW sections + Tool Box Meeting page) and **SOTO** (Statement of Turn On, E(EI)Reg5(4)) built, both with their own screens, signatures and PDF layout |
| 2.6.5 | Special Project: the report summary keeps only **Subject** — Date, Location, Attendees, Issue Investigated, Findings and Actions Required removed from both the form and the PDF |
| 2.6.4 | Inspection E1R1: answer boxes shortened to 4.1 mm so neighbouring rows no longer merge into one ladder (row pitch unchanged, page layout unchanged) |
| 2.6.3 | Inspection E1R1: the failed mark also prints as a drawn cross ✗ instead of the letter "X" ("NA" stays as text) |
| 2.6.2 | Inspection E1R1: the acceptable mark prints as a drawn tick ✓ instead of the letter "V" |
| 2.6.1 | Special Project: upload / change / reset the report logo from the report screen |
| 2.6.0 | Special Project module: PROJECT SITE REPORT on letter paper — particulars, report summary, rectifications table, two signatures, site photo pages |
| 2.5.7 | Servicing EMA: a row with photos prints "See Attached" in the Remarks column, and the typed wording prints as the Remark under the photos |
| 2.5.6 | E1R1 report renamed to `Inspection Report - INP<number>.pdf`; one shared INP sequence for E1R1 / Rectification / Servicing EMA; `Ref:` printed on the PDF |
| 2.5.5 | Servicing EMA: photos auto-fill "See Attached"; items 6–8 print as circled Y / N |
| 2.5.4 | Presets (searchable) available in Rectification photo remarks and Servicing EMA rows |
| 2.5.3 | Servicing EMA module (switchroom servicing & BI tightening) |
| 2.5.2 | Rectification: photo Stage, printed timestamp, uploadable report logo |
| 2.5.1 | Handover title rule now measured from the printed text width |
| 2.5.0 | Handover of Blocks module |
| 2.4.1 | Photo remarks no longer overlap the next row |
| 2.4.0 | Rectification (LEW Attendance Report) module |
| 2.3.0 | PTW module with signature capture |
| 2.2.0 | Mak Registry import: 9,415 buildings with active flag |
| 2.1.0 | Town council master list |
| 2.0.0 | Split from Google Apps Script into a single offline file |
