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
| Images | `.png` `.jpg` … | Image link, or embedded as base64 |

Not supported: old binary `.doc` / `.ppt` (save as `.docx` / `.pptx` first) and scanned PDFs with no text layer (they need OCR first).

## How to use

1. Open the page.
2. Drop one or more files on it, or click to choose them.
3. Check the **Preview**, or switch to **Markdown** to see and edit the raw text.
4. **Copy**, **Download .md**, **Download all (.zip)**, or **Download combined .md**.

**Options** let you add the file name as a heading, embed images, mark PDF page breaks, turn PDF heading detection on/off, include PowerPoint speaker notes, and include hidden Excel sheets.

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
- [marked](https://marked.js.org/) + [DOMPurify](https://github.com/cure53/DOMPurify) — safe preview

An internet connection is needed the first time the page loads the libraries. The files themselves are processed locally.
