# Sandcastle Tutoring site

A single static page. No build step. Fonts are included in `assets/fonts`, so nothing loads from other sites.

## Before it is ready for the public

Every placeholder is marked with the word TODO and shown with a yellow highlight on the page. Find them all with:

    grep -n TODO index.html

Fill them in, then check that nothing yellow remains. Add your photos and results images to `images/` (see `images/README.md`).

## Publishing

The site is served by GitHub Pages from the `main` branch, root folder. Any change pushed to `main` goes live within a minute or two.

## QR code

The QR code encodes the final web address and can't change once printed. If you rename the repository or add a custom domain, the address changes, so settle that first.
