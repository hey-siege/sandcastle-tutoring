# Images

Images used on the page. Replace a file with one of the same name to update it; no code changes needed.

| File | Where it appears |
| --- | --- |
| `seth-caitlin.jpg` | Illustration beside the headline |
| `seth.jpg` | Seth's portrait (900 x 1200, 3 by 4 portrait crop) |
| `caitlin.jpg` | Caitlin's portrait (900 x 1200, 3 by 4 portrait crop) |
| `seth-note.webp` | Seth's handwritten note |
| `caitlin-note.webp` | Caitlin's handwritten note |

Keep each image under about 500 KB so the page loads quickly on a phone.

Full-size source files live in `/originals` at the root of the project.

## Site icon

The browser-tab favicon and home-screen icons are made from `originals/sandcastle-mascot-original.png` and live in `assets/icons/`, with `favicon.ico` and `site.webmanifest` at the project root. They're linked from the `<head>` of `index.html`.

| File | Used for |
| --- | --- |
| `favicon.ico` | Browser tab (16, 32 and 48 px) |
| `assets/icons/favicon-32.png` | Browser tab on modern browsers |
| `assets/icons/apple-touch-icon.png` | iPhone/iPad home screen (180 px, light background) |
| `assets/icons/icon-192.png`, `icon-512.png` | Android home screen and bookmarks |
| `assets/icons/icon-maskable-512.png` | Android adaptive icon (extra padding so it survives circle/squircle crops) |
| `assets/icons/logo-128.png` | Logo beside "Sandcastle Tutoring" in the header (no circle, transparent background) |

The favicon and home-screen icons show the mascot on a white circle with a thin pale-blue edge; the header logo is the mascot on its own.

To change the icon, regenerate all of these from a new source image so they stay matched.
