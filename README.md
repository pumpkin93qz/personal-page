# Qi Zhang — Personal Academic Website

An English-language academic website for Qi Zhang, a PhD candidate in psycholinguistics at the Leiden University Centre for Linguistics.

## Site structure

- `index.html` — Home and research-interest overview
- `research.html` — Research profile and methods
- `publication.html` — Publications, theses, and conference presentations
- `cv.html` — Embedded and downloadable PDF curriculum vitae

## Technical architecture

The website is intentionally lightweight:

- semantic HTML5 for content and structure
- one shared CSS file for layout, responsive design, and visual styling
- a small vanilla JavaScript file for the mobile navigation and copyright year
- no framework, build step, backend, database, or external font dependency

The source portrait is `Portrait.jpg`. Research and publication content is based on `CV_Qi Zhang_07_15.docx`; the CV page displays `CV_Qi Zhang_07_15.pdf`. All content follows the scope defined in `spec.md` and `brief.md`.

## Run locally

Open `index.html` directly in a browser, or serve the folder with any static file server. For example:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Project status

The four-page website now includes a complete Home page, research profile, publication and conference record, and an embedded downloadable CV. Shared responsive navigation and styling support desktop and mobile layouts.
