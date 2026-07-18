# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Static personal academic website (GitHub Pages style). No build system, package manager, or preprocessor — just plain HTML, CSS, and JS served directly.

## Development

Open `index.html` in a browser to preview. No build or install step required.

To serve locally (optional):
```
python3 -m http.server 8000
```

There are no tests or linters configured.

## Architecture

- `index.html` — Main page. Single-page layout with sections: profile/bio, updates, and research publications. Fixed-width (1000px) with a sticky header nav.
- `assets/css/style.css` — All styling. Uses CSS custom properties for colors (blues from Columbia palette, pink accent). Font: Source Sans Pro via Google Fonts.
- `assets/images/` — Profile photo, research thumbnails (mix of `.mp4` video loops and `.png` images).
- `assets/files/cv.pdf` — CV download.
- `umi/` — Standalone sub-app for UMI project QR code utilities (`qrutc/`, `qrlocal/`), uses jQuery and a custom `qrcodeborder.js`.

## Conventions

- Research entries in `index.html` follow a repeating pattern: thumbnail (video or image), title link, author list with the site owner bolded, venue, award highlights, and paper links (Website/ArXiv/Video).
- Links use `pink1` accent color (`#F9564F`); headings and name use `blue1` (`rgb(2,33,105)`).
- Award text uses `<strong>` which is styled gold (`#fdc450`).
