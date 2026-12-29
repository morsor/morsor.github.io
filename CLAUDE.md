# morsor.dk — Project Instructions

## What this site is

Static GitHub Pages site for morsor.dk / Morten Sørensen, a freelance enterprise Java consultant. Simple one-page-per-language "visitkort" (business card) site: profile, skills, contact info, CV download.

This is NOT a web app. Simplicity, fast load, and easy maintenance outrank features.

## Structure

- `index.html` — landing page (currently no separate landing design; check before changing)
- `danish.html` — Danish version (primary)
- `english.html` — English version (must stay structurally identical to danish.html)
- `css/` — stylesheets

* `img/` — images
* `download/` — CV PDFs; the Danish page links to `download/cv-morten-sorensen-danish.pdf`

## Rules — content

- NEVER alter, reformat, or re-type the literal business data: address, email, phone, CVR number, bank details, copyright years. Copy exact strings if markup must change; ask before touching any of these.
- The Danish and English pages must remain mirror images: any structural change to one is made to the other in the same session.
- Do not translate between the two pages — use the existing text on each page.
- Keep existing URLs and filenames stable (`danish.html`, `english.html`, the CV PDF path) — they may be bookmarked or linked externally.

## Rules — tech

- Deployment is `git push` to master; GitHub Pages serves the site. No build step, no bundler, no npm.
- Preferred approach: plain modern HTML + CSS (+ vanilla JS only if genuinely needed). Introduce no frameworks, preprocessors, or dependency downloads.
- Single shared stylesheet is fine; keep pages lean (site should load fast on mobile).
- Keep/ensure responsive layout down to ~360px width.
- Basic accessibility: semantic HTML5 elements, alt texts on images, sufficient contrast, visible focus states.

## Verify before finishing

- Open BOTH danish.html and english.html locally in a browser and check they render identically apart from language.
- Confirm the CV PDF link and mailto/phone links still resolve.
- Validate HTML (typos in hand-written markup are the main regression risk here).

## Style direction

Clean, typographic, lots of whitespace; professional consulting feel. No stock photos. 

The audience is IT hiring managers and consultancies in Denmark. Tone is understated and professional.