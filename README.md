# PDFKit

A clean, mobile-first PDF toolkit that runs entirely in your browser. Your documents stay on your device—there is no account, backend, or file upload.

## Live demo

https://anilsingh213.github.io/pdfkit/

## Features

- **Merge PDFs** — combine multiple PDF documents into one file.
- **Images to PDF** — convert PNG, JPEG, and WebP images into a PDF.
- **Rotate PDF** — rotate every page of a PDF by 90 degrees.
- **Extract pages** — export the first page from each selected PDF.
- **Responsive UI** — designed for phones, tablets, and desktops.
- **Privacy-first processing** — supported operations run locally in your browser.

## Use PDFKit

Open the live demo, choose a tool, add your files, and create your PDF. Each file is limited to 50 MB. Keep the browser tab open while a tool is processing your documents.

## Technology

- HTML, CSS, and vanilla JavaScript
- [pdf-lib](https://pdf-lib.js.org/) for PDF processing (loaded from CDN)
- Google Fonts: DM Sans and Space Grotesk

No build step or backend is required.

## Deployment

The repository includes a GitHub Actions workflow that publishes the root of the `main` branch to GitHub Pages whenever changes are pushed. The workflow also attempts to enable Pages automatically.

## Privacy

PDFKit does not upload your documents to a server. Files are read and processed in your browser.