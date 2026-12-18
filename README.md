# File → Markdown

A single-page tool that converts documents to clean Markdown. It runs entirely in the browser, so files are never uploaded anywhere. Inspired by Microsoft's [MarkItDown](https://github.com/microsoft/markitdown).

**Live page:** https://joaogoncalvescstp-oss.github.io/markdown/ (after GitHub Pages is turned on, see below)

## Supported files

| Type | Extensions | What you get |
| --- | --- | --- |
| Word | `.docx` | Headings, bold/italic, lists, tables, links; images as placeholders or embedded |
| PDF | `.pdf` | Text with headings detected from font size, paragraphs, bullet lists, page markers |
| Excel | `.xlsx` `.xlsm` `.xls` `.ods` | One Markdown table per sheet (hidden sheets skipped by default) |
| CSV / TSV | `.csv` `.tsv` | A Markdown table |
| PowerPoint | `.pptx` | One section per slide: title, bullets (with levels), tables, speaker notes |
| HTML | `.html` `.htm` | Headings, links, lists, tables |
| Data / code | `.json` `.xml` `.kml` `.gpx` `.lsp` `.py` `.js` `.sql` `.yaml` … | Fenced code block (JSON is pretty-printed) |
| Text | `.txt` `.md` | Passed through |
| Scans & photos | scanned `.pdf`, `.png` `.jpg` `.webp` … | Text read with OCR, with headings, paragraphs and lists |

Not supported: old binary `.doc` / `.ppt` (save as `.docx` / `.pptx` first). Handwriting is not read reliably.

## OCR (scanned PDFs and photos)

- Uses [Tesseract.js](https://github.com/naptha/tesseract.js) v7 with the LSTM engine and Tesseract's most accurate **"best"** trained models.
- In a PDF, each page is checked on its own. Pages with a real text layer are read directly (exact); pages without one are rendered at 300 DPI and read with OCR. Mixed PDFs work.
- Photos are upscaled when small, auto-straightened, and corrected for phone rotation.
- Languages: English (default), Portuguese, Spanish, French, German, or English + one of them.
- Option **"re-read every PDF page"** forces OCR even where text exists (useful when a PDF's text layer is broken).
- The first OCR run downloads about 3 MB per language; the browser caches it after that.

## Quality rating

Every result gets a rating: ★ to ★★★★★ and a percentage.

| Rating | Score |
| --- | --- |
| ★★★★★ Excellent | 95–100% |
| ★★★★ Very good | 85–94% |
| ★★★ Good | 70–84% |
| ★★ Fair | 50–69% |
| ★ Poor | below 50% |

- **Direct text** (Word, Excel, PowerPoint, text PDFs…): the text comes straight from the file, so it is exact. The score only drops if the text layer looks broken (unknown symbols or missing-font codes).
- **OCR**: the OCR engine's average confidence per character. Clean scans usually score 90–97%.
- **Mixed**: a blend of both, weighted by how much text came from each.
- OCR results also list **uncertain words** (under 75% confidence) with their page number, so you know what to check.
- Below 70%, the tool warns that much of the text is probably wrong.

The rating measures how reliably the *text* was read, not the layout. Always check numbers (bearings, distances, coordinates) against the original.

## How to use

1. Open the page.
2. Drop one or more files on it, or click to choose them.
3. Check the **Preview**, or switch to **Markdown** to see and edit the raw text.
4. **Copy**, **Download .md**, **Download all (.zip)**, or **Download combined .md**.

**Options** let you add the file name as a heading, embed images, mark PDF page breaks, turn PDF heading detection on/off, include PowerPoint speaker notes, include hidden Excel sheets, and control OCR (on/off, force on every page, language).

## Turn on GitHub Pages

1. In the repo, go to **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to *Deploy from a branch*.
3. Choose branch **main**, folder **/ (root)**, and click **Save**.
4. After a minute the page is live at the link above.

## How it works

Everything is in `index.html`. It loads these open-source libraries from jsDelivr (pinned versions):

- [mammoth](https://github.com/mwilliamson/mammoth.js) — Word to HTML
- [Turndown](https://github.com/mixmark-io/turndown) + GFM plugin — HTML to Markdown
- [PDF.js](https://github.com/mozilla/pdf.js) — PDF text extraction
- [SheetJS](https://sheetjs.com/) — Excel / CSV
- [JSZip](https://stuk.github.io/jszip/) — reading `.pptx`, building the zip download
- [Tesseract.js](https://github.com/naptha/tesseract.js) — OCR for scans and photos
- [marked](https://marked.js.org/) + [DOMPurify](https://github.com/cure53/DOMPurify) — safe preview

An internet connection is needed to load the libraries (and OCR language models the first time). The files themselves are processed locally and never uploaded.
