# PDFKit

A mobile-first, browser-based PDF utility. No account and no document upload: supported operations run locally in the user's browser.

## Live demo

After GitHub Pages is enabled for this repository, the site is available at:

https://anilsingh213.github.io/pdfkit/

## Features

- Merge multiple PDFs
- Convert PNG/JPEG images into a PDF
- Rotate every page in a PDF by 90°
- Extract the first page from each selected PDF
- Responsive layout for mobile, tablet and desktop
- Local file processing; files are not sent to a PDFKit server

## Run locally

Open `index.html` in a modern browser. The PDF library is loaded from a CDN, so an internet connection is required.

## Deploy with GitHub Pages

In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/ (root)**, then save. GitHub will publish the site at the Live demo URL above.

## Notes

- Maximum selected file size: 50 MB per file.
- Merge and rotate accept PDFs; Images to PDF accepts PNG/JPEG; Extract pages exports the first page of each selected PDF.
- PDFKit is a static frontend. It does not need a backend or environment variables.
