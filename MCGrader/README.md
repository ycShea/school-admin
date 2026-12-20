🔗 **[Click here to access the Live Tool](https://ycshea.github.io/school-admin/MCGrader/)** · 📖 **[User Guide (Google Doc)](https://docs.google.com/document/d/1ayuaJ1GIlIRfJYqdfAbawPnXlqyIY0vHoqVI09Y6Kz8/edit)**

# MC Answer Sheet Marker

A browser-based tool for marking **scanned multiple-choice answer sheets** in the HKUGA College format (80 questions, options A–D, with Level / Class / Class No bubbles).

Everything runs in your web browser on your own computer. **Scans are not uploaded anywhere**, and the page does not use cookies or browser storage.

---

## What it does

- Marks scanned sheets against an answer key (a filled-in answer sheet, or an Excel / CSV file).
- Reads the **Level, Class and Class No** bubbles, and suggests the ID when a bubble is unclear but the answer is certain from the neighbouring sheets.
- Flags what needs a human check (unclear IDs, duplicate Class No, double marks, blank questions) and shows a **picture** of each question so you can decide with one click.
- Lets you add **remarks** for each student (ready-made, colour-coded choices plus your own text).
- Exports **Excel** (TAT, Summary, Question Analysis, Class Analysis, Marks) and **marked PDFs** (circles on the correct answers, score, remarks).
- **Save progress / Load progress** so you can carry on another day.
- Works for sheets **with or without the four black corner squares**.

## Quick start

1. Open the **[live tool](https://ycshea.github.io/school-admin/MCGrader/)** (Chrome or Edge recommended).
2. **Step 1 – Answer key:** choose a filled-in answer sheet (TIFF / PDF / JPG / PNG) or an Excel / CSV key. Wait for *✓ Key loaded*.
3. **Step 2 – Student sheets:** choose the scan files. Marking starts by itself.
4. Check the coloured rows, fix what is flagged, add remarks if you wish.
5. **Export to Excel** and / or **Export marked sheets (PDF)**.

See the **[User Guide](https://docs.google.com/document/d/1ayuaJ1GIlIRfJYqdfAbawPnXlqyIY0vHoqVI09Y6Kz8/edit)** for the full walk-through.

## Row colours

| Colour | Meaning |
|---|---|
| Pale red | ID unclear, or two students have the same Class No |
| Purple | Many blanks (more than 30% blank) |
| Orange | Double marks |
| Yellow | One or more blank questions |
| No colour | Nothing to check |

If a row has several problems, the colour follows this order: pale red, purple, orange, yellow.

## Marking and thresholds

- Every sheet is first marked with the **Mark threshold** (default **0.20**): how dark a box must be (0 = white, 1 = black) to count as a mark.
- A student with a blank question is **marked again at 0.05 automatically** (same as pressing *Set 0.05 to mark all faint marks*). Questions that are still blank are shown for you to decide. This can be switched off with the tick *Auto re-mark students with blank questions at 0.05*.
- The page never uses a cutoff below the sheet's own empty-box level + 0.10, so grey paper or scanner noise is not read as pencil. The sheet then shows *(auto cutoff 0.11)*.
- Each flagged sheet has its own threshold slider and a **Reset** button.

## Exports

**Excel** (file name follows the *File name* box, e.g. `2627_S5_Term_Exam_MC.xlsx`):

| Sheet | Content |
|---|---|
| TAT | Level, Class, Class No and every answer; green = multiple marked, blue = correct, pale yellow = incorrect, white = blank |
| Summary | One line per student: Level, Class, Class No, Score, Total, Multiple, Blank, Remarks |
| Question Analysis | Per question: counts and % for A, B, C, D, blank, multiple; correct count and %; rating |
| Class Analysis | Per question: correct count and % for the level and for each class |
| Marks (1=correct) | 1 / 0 per question, with remarks |
| Unread sheets | Only if some sheets could not be read |

**Marked PDF** (one PDF for everyone, or one PDF per student in a `.zip`; 150 dpi or 100 dpi):

- green circle = correct, red circle on the correct box = wrong, orange circle + "double marked", purple circle + "blank";
- score in the MARKS box, remarks as bullet points in the free answer columns;
- optional red circles on the correct Level / Class / Class No bubbles.

**File name rule:** `<school year>_<level>_<exam>_MC`, e.g. `2627_S5_Term_Exam_MC`. The school year runs September–August. S1–S5: Sep–Mar = `Term_Exam`, Apr–Aug = `Final_Exam`. S6 = `Mock_Exam`. The level comes from the students' IDs, the key sheet or the key file name.

**Progress file:** `Save progress` writes a `.json` file (a *Save as* window in Chrome / Edge). `Load progress` restores the key, sheets, corrections and remarks. Scan files are never saved: choose them again to get pictures back or to export the PDF.

## Scanning tips

- **300 dpi** (150 dpi also works; below ~100 dpi is unreliable).
- **Grayscale** (8-bit), not black-and-white.
- **PDF or TIFF**, one sheet per page. JPG / PNG at high quality also work.
- **A4, upright and straight**, whole page in the scan. Turn off auto-crop and auto-rotate.
- Turn off automatic enhancements (background removal, sharpening, text mode). Keep the glass clean and the lid closed.

## Privacy and security

- Marking happens **in the browser**. Scan data is held in memory only and is cleared when the page is refreshed or closed.
- The page downloads its helper libraries (listed below) from public CDNs. Only code is downloaded; no student data is sent.
- Exported files (Excel, PDF, zip, progress `.json`) contain student information, including handwriting pictures. Store and delete them as you would any student record.
- For maximum safety, the libraries can be hosted on the school's own server and the `<script src>` lines changed to point there.

## For maintainers

### Files

```
school-admin/
└── MCGrader/
    └── index.html     ← the whole tool in one file (rename mc_marker.html to index.html)
```

### Hosting on GitHub Pages

1. Put `index.html` in the `MCGrader` folder of the repository.
2. In **Settings → Pages**, publish from the main branch.
3. The tool is then at `https://ycshea.github.io/school-admin/MCGrader/`.

To update the tool, replace `index.html` and commit. Hard-refresh (Ctrl+F5) to clear the cached copy.

### Settings

**The User Guide link** (the Google Doc shown beside *Scanning tips*) is in the very first lines of `index.html`, so it is easy to change:

```html
<script>const USER_GUIDE_URL='https://docs.google.com/document/d/1ayuaJ1GIlIRfJYqdfAbawPnXlqyIY0vHoqVI09Y6Kz8/edit';</script>
```

The other settings are near the top of the main `<script>` in `index.html`:

```js
const ATTACH_HEADER_DEFAULT=false;  // true = add a "Results with images" sheet (name pictures) to the Excel file
const THRESHOLD_DEFAULT=0.2;        // starting Mark threshold
const AUTO_005_DEFAULT=true;        // automatically re-mark students with blank questions at 0.05
const WARN_IF_NOT_EXPORTED=true;    // warn on MARK A NEW TEST when no Excel/PDF/zip was exported
const AUTO_BLANK_MIN=2;             // auto-tick the "Do not leave questions blank" remark at this many blanks
const AUTO_DOUBLE_MIN=2;            // auto-tick the "Erase wrong answers" remark at this many double marks
const TIPS_OPEN_DEFAULT=false;      // "Scanning tips" box open when the page opens
const ZOOM_MODE='click';            // 'click' (＋ icon) or 'hover' to enlarge pictures
const DRAG_SCROLL_DEFAULT=true;     // drag the page with the mouse to scroll
const REMARK_OPTIONS=[ ... ];       // the remark choices; g = colour group (1–4)
```

### Libraries (loaded from CDNs)

| Library | Version | Used for |
|---|---|---|
| SheetJS (xlsx) | 0.18.5 | reading Excel / CSV keys, sample key |
| ExcelJS | 4.4.0 | writing the results workbook |
| jsPDF | 2.5.1 | marked PDFs |
| JSZip | 3.10.1 | the per-student PDF `.zip` |
| UTIF.js (+ pako) | 3.1.0 (2.1.0) | reading TIFF scans |
| pdf.js | 3.11.174 | reading PDF scans |

### How the sheet is read (short version)

- The sheet is aligned using the **four black corner squares**; if they are missing, using the **320 printed answer boxes** (the candidate positions are scored by how many different boxes line up, and the sheet is rejected rather than misread if too few do).
- Even when corner squares exist, the answer-box positions are fine-tuned from the printed boxes.
- Each box's darkness is measured in a window inside the printed box. ID bubbles are chosen by comparing them with the other bubbles in the same row.
- Layout positions are measured from the HKUGA MC answer sheet. A different sheet layout needs the position constants in the script updated.

## Limitations

- Designed for the **HKUGA College MC answer sheet** layout only (80 questions, A–D). Sheets must be upright; sideways or upside-down scans are not corrected.
- Needs an internet connection to load the helper libraries.
- The page is checked on a small set of real scans. Please spot-check the first batch of any new scanner or class set.
- The *Save as* window for **Save progress** works in Chrome and Edge. Firefox and Safari download the file instead.
- Marked PDFs are drawn on the scans in grayscale.
