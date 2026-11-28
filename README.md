# PDFKit

**PDFKit** is a light-first, responsive PDF workspace with practical document tools that run in the browser. No account or PDFKit server upload is required.

## Live site

https://anilsingh213.github.io/pdfkit/

## Tools

### Organize PDF
- Merge multiple PDF files
- Split a PDF by page range
- Extract selected pages
- Delete selected pages
- Rotate all pages
- Reorder pages using a custom page sequence

### Convert PDF
- Convert PNG, JPEG and WebP images into a PDF
- Render PDF pages as PNG images (downloaded together as a ZIP)
- Extract selectable text from a PDF into a TXT file

### Edit and sign
- Add a text watermark to every page
- Add page numbers with position and starting number controls
- Add custom text to pages
- Draw and place a signature on each page
- Edit title, author, subject and keywords metadata

### PDF utilities
- Optimize/rewrite PDFs with PDF object streams (the result may or may not be smaller)
- Inspect PDF page count, page dimensions, file size and metadata

## Design and experience
- Light theme by default, with an optional dark theme
- Responsive desktop, tablet and mobile layouts
- Font Awesome icons and searchable tool cards
- Recent activity history stored locally in the browser
- Drag-and-drop file selection
- Per-file 50 MB limit

## Technology
- HTML, CSS and vanilla JavaScript
- [pdf-lib](https://pdf-lib.js.org/) for PDF editing and generation
- [PDF.js](https://mozilla.github.io/pdf.js/) for PDF text extraction and page rendering
- [JSZip](https://stuk.github.io/jszip/) for bundling rendered pages
- Font Awesome 6 Free icons

## Privacy
PDFKit has no application backend. Supported file operations happen locally in your browser. Recent activity stores file names and timestamps in local browser storage; it does not store document contents. External CDN libraries and Google Fonts are loaded over the internet.

## Important limitations
- PDF-to-text extracts selectable text; it does not perform OCR on scanned image-only pages.
- PDF optimization rewrites the PDF structure but cannot guarantee a smaller file.
- Digital certificate signatures, password encryption/decryption, redaction, OCR, advanced form editing and Office-format conversion are not implemented.
- A drawn signature is a visual mark, not a certificate-backed digital signature or identity verification.
- Large PDFs can use substantial browser memory. Keep the tab open until processing finishes.

## Deployment
The GitHub Actions workflow at `.github/workflows/deploy-pages.yml` publishes the repository root to GitHub Pages on pushes to `main` and supports manual workflow dispatch. The workflow requests Pages enablement; repository Pages permissions and the first deployment may still need to be confirmed in GitHub Settings.

## Local use
Open `index.html` in a modern browser with an internet connection so the external libraries and fonts can load.
