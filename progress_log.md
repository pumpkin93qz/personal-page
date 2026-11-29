# Progress Log

## 2026-07-29 — Project brief confirmed

- User confirmed `brief.md` as the governing interpretation of `spec.md`.
- Confirmed a four-page English website: Home, Research, Publication, and CV.
- Confirmed that implementation will proceed in stages and each new stage requires a plan and user approval.

## 2026-07-29 — Phase 1: foundation and Home page

### Approved scope

- Establish the shared page structure, navigation, visual system, and responsive behaviour.
- Complete the Home page.
- Create content-ready foundations for Research, Publication, and CV.
- Document the architecture and implementation decisions.

### Decisions

- Selected semantic HTML, shared CSS, and minimal vanilla JavaScript.
- No framework, backend, database, build tooling, analytics, or external font service was introduced.
- Used `Portrait.jpg` as the Home page portrait.
- Did not use `background_photo.jpg` in this phase because the portrait-led layout provides a clearer visual focus.
- Used the Leiden University academic email as the sole direct contact address.
- Excluded the mobile number, home/private email, and detailed address from the public pages.
- Included verified LinkedIn, ResearchGate, X/Twitter, and ORCID links from the supplied CV.
- Kept Research, Publication, and CV as styled page foundations; their full content remains for later approved phases.

### Files

- Added `index.html`, `research.html`, `publication.html`, and `cv.html`.
- Added shared `styles.css` and `script.js`.
- Expanded `README.md` with the site structure, architecture, and local run instructions.
- Added this progress log.

### Validation

- Confirmed `script.js` passes Node.js syntax validation.
- Confirmed all four pages contain a document title, meta description, English language declaration, main landmark, single H1, and current-page navigation state.
- Confirmed all local `href` and `src` references resolve to existing files.
- Served the project locally and confirmed HTTP 200 responses for all four pages, the shared CSS and JavaScript, and the portrait image.
- Confirmed the stylesheet includes mobile breakpoints, visible keyboard focus treatment, reduced-motion support, a skip link, and accessible mobile-menu labelling.

## 2026-07-29 — Phase 2: full content and PDF CV

### Approved scope

- Correct the portrait proportions on the Home page.
- Complete the Research and Publication pages using the supplied CV.
- Use the supplied `CV_Qi Zhang_07_15.pdf` directly on the CV page.

### Decisions and changes

- Removed the forced 4:5 portrait crop and restored the source image’s natural aspect ratio.
- Added the current PhD project, selected earlier research projects, and research methods to the Research page.
- Added submitted work, publications, theses, and selected conference presentations to the Publication page.
- Embedded the seven-page PDF CV and added separate open and download actions.
- Retained the exact singular navigation label “Publication” required by `spec.md`.
- Added no unverified DOI, publication URL, or additional academic claim.

### Validation

- Confirmed all four HTML documents retain the required metadata, main landmark, single H1, and current-page navigation state.
- Confirmed all referenced local resources exist, including the URL-encoded PDF filename.
- Confirmed the supplied CV is a valid seven-page PDF.
- Confirmed JavaScript syntax validation passes.
- Confirmed HTTP 200 responses through the active preview server for all pages, shared assets, the portrait, and the PDF.

## 2026-07-29 — Typography and page-width refinement

### Approved changes

- Removed the “Qi Zhang” text beside the QZ navigation mark while retaining an accessible Home label.
- Reduced the Home name heading and all three inner-page display headings.
- Refined heading letter spacing and vertical rhythm for a calmer visual hierarchy.
- Expanded the Research, Publication, and CV page content areas from 960px to a maximum of 1180px to reduce excessive side whitespace.
- Added smaller, proportionate heading sizes for mobile screens.

### Validation

- Confirmed all four headers display only the QZ mark while preserving the accessible “Qi Zhang, home” label.
- Confirmed all pages retain a single H1 and correct current-page navigation state.
- Confirmed the reduced Home and inner-page heading scales and the 1180px content-width rules are active in the shared stylesheet.
- Confirmed HTTP 200 responses for all four updated pages and the shared stylesheet through the active preview server.

## 2026-07-29 — End-of-session checkpoint

### Current state

- The four-page static website is complete and runnable without a build step.
- Home includes the corrected full-ratio portrait, academic profile, research interests, contact email, and external profile links.
- Research includes the current PhD project, selected earlier projects, and research methods.
- Publication includes submitted work, publications, theses, and selected conference presentations.
- CV embeds and links to the supplied seven-page `CV_Qi Zhang_07_15.pdf`.
- Shared navigation, responsive layouts, mobile menu, keyboard focus states, skip links, and reduced-motion support are in place.
- The latest visual refinement leaves only the QZ mark in the header, reduces display-heading sizes, and expands inner-page content to a maximum width of 1180px.

### Verified status

- All four pages and required local assets returned HTTP 200 in the latest preview check.
- JavaScript syntax, local resource references, page landmarks, single-H1 structure, and current navigation states passed validation.
- No framework, dependency installation, backend, database, analytics, or deployment was added.

### Continue next time

1. Read `spec.md`, `brief.md`, and this checkpoint before making changes.
2. Review the current pages locally with `python3 -m http.server 8000`.
3. Collect the user’s next visual or content feedback.
4. Submit a specific plan and wait for confirmation before changing files.

### Repository note

- Work remains in the working tree and has not been committed to Git.
- Existing source documents and image assets have been preserved unchanged.

## 2026-11-29 — Homepage portrait

- Placed the approved portrait beside Qi Zhang’s name and Leiden University affiliation on the homepage.
- Checked the portrait at desktop and mobile widths and verified that it appears when navigating back to Home.

## 2026-11-29 — Research figures

- Added the ERP waveforms and scalp topographies alongside the Research introduction and linked each thumbnail to its original PNG.
- Checked both Research entry points, the desktop layout, and the layout at a mobile width of 390 pixels.
