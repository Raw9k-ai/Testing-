# Page2PDF — Android-friendly renewal starter

This is a safe mobile-first replacement direction for the old downloader UI. It does **not** scrape Studocu or circumvent authentication, paywalls, blur, anti-bot checks, or access controls. It opens a supplied document URL in the browser and converts image pages the user selects into a PDF locally in the browser.

## Features
- Responsive Android-first interface and installable PWA shell
- Paste-and-open document link
- Multi-select page screenshots/images, camera capture, and clipboard image paste (where browser permissions allow)
- Page thumbnails, move up/down, remove/clear
- Local PDF creation using pdf-lib (loaded from jsDelivr)
- No upload endpoint; selected page images stay in the browser

## Run locally
Serve this folder over localhost (service workers require localhost or HTTPS). For example:

```bash
python -m http.server 8000
```

Open `http://localhost:8000`.

## Deploy to GitHub Pages
1. Create a new branch in your fork.
2. Copy `index.html`, `manifest.webmanifest`, and `sw.js` to the repository root.
3. Commit and push.
4. In repository Settings → Pages, deploy from the `main` branch and `/ (root)`.

## Notes
- The original repository README says the hosted service is `getthispdf.com` and that the repository contains only the README and GPL-3.0 license; the old extension implementation is described as outdated.
- This starter does not automatically extract or crawl Studocu pages. Studocu’s published terms restrict scraping and tools intended to circumvent technical protections; use its own download feature where available, or add images/files you are authorized to copy. It only assembles user-selected images. Verify rights before copying or sharing document content.
- If you fork the GPL-3.0 project and incorporate its code, retain the license and attribution notices as required by GPL-3.0.
