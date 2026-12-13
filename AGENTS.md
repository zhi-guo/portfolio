# zhiguo-portfolio

## Purpose
Long-term static personal portfolio website for 指锅 (Biomedical Engineering undergraduate), showcasing Visual/PPT Design, Embedded Hardware Projects (with multi-photo carousels & live demo video), and Hand-Drawn Illustrations.

## File Ownership
- `index.html`: Self-contained static portfolio page (HTML + CSS + vanilla JS, relative paths only so it works via `file://`, localhost, and GitHub Pages).
- `assets/`: Web-optimized images (`.jpg`) and videos (`.mp4`). Private info (poster QR codes, canvas real name) has been retouched/blurred.

## Verification
- Confirm all `assets/*` references in `index.html` exist with zero broken links.
- Verify responsive layout, category filter, horizontal carousels (4-tab Mechanical Flower gallery + Flip-Card gallery), video playback, and Lightbox prev/next navigation.

## Cleanup & Publishing
- Keep `assets/` clean with no unreferenced media files.
- Do not push to GitHub / GitHub Pages until the user reviews the local preview and explicitly approves publishing.
