# SynapticCalendar

A live calendar and clock drawn as a glowing web of nodes.

![2026 green](kmc_20251218_224035.png)

Every moment lights up a single path through the columns: the current year, month, weekday, day, hour, minute and second are linked together like a signal travelling through a neural network. The whole app is one `index.html` file with no build step and no dependencies.

## Features

- **Live time**: updates every second, aligned to the clock.
- **Seven columns**: year, month, weekday, day, hour, minute, second. Show or hide any of them; the remaining columns re-space themselves automatically.
- **Two color themes**: green and cyan.
- **Fonts**: system monospace by default, or Inter, Roboto Mono, IBM Plex Mono, IBM Plex Sans, Noto Sans, Noto Sans Mono, Noto Serif, and the system sans-serif and serif. Google Fonts are loaded only when you pick one.
- **Optional details**: web lines between columns, the date and time in the top-left corner, and the "Slovjinika" label at the bottom.
- **Fullscreen mode** with controls that fade out when idle.
- **English and Ukrainian**: the language is detected from the browser and can be changed manually. Month and weekday names come from `Intl`.
- **Remembers your settings** in `localStorage`.
- **Sharp on any screen**: the 16:9 canvas is scaled to fit the window and respects high-DPI displays.

## Controls

| Action | How |
| --- | --- |
| Open or close settings | Settings button, or press `S` |
| Toggle fullscreen | Fullscreen button, press `F`, or double-click the canvas |

Fullscreen is not available on iPhone browsers, so the button is hidden there.

## Run locally

Open `index.html` in any modern browser. Or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy to GitHub Pages

1. Put `index.html` and `sitemap.xml` in the repository root.
2. In **Settings → Pages**, choose **Deploy from a branch**, then your main branch and the `/ (root)` folder.
3. The site will be available at `https://<user>.github.io/<repo>/`.

If your address differs from `https://slovjinika.github.io/SynapticCalendar/`, update it in `index.html` (`canonical`, `og:url`, JSON-LD) and in `sitemap.xml`.

### Search indexing

The page ships with a title, meta description, canonical URL, Open Graph tags and JSON-LD. To get it into Google, add the site to [Google Search Console](https://search.google.com/search-console), submit `sitemap.xml` and request indexing for the home page.

## Customize

Everything lives in the `<script>` at the bottom of `index.html`:

- `TH`: color themes. Add your own set of four colors.
- `FONTS`: the font list. `gf('Family Name', 'generic')` adds a Google Font.
- `DEF`: layout of each column (font size, node spacing).
- `T`: interface texts for each language.

## Privacy

The page makes no network requests unless you choose a Google Font, in which case the font files are fetched from Google Fonts. Settings never leave your browser.

## Credits

Made by [Slovjinika](https://github.com/slovjinika). It started as a Python and Pillow script that rendered one calendar image per day.
