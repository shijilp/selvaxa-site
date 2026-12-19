# selvaxa home page (selvaxa.com)

The marketing home page for selvaxa: what it does, which businesses it suits (aimed first at
salons and beauty parlours), its advantages, a video tour, an FAQ and a contact email
(info@falcontreedigital.com). English at `https://selvaxa.com/`, Arabic at `https://selvaxa.com/ar/`.

A second page, the **setup guide**, shows the owner setup video (sign-up to the first booking) with
an English/Arabic switch and a list of steps that jump the video to each one. English at
`https://selvaxa.com/setup/`, Arabic at `https://selvaxa.com/ar/setup/`. The homepage links to it
from the top bar and from the How it works section.

## Editing

Edit **`page.html`** (homepage) or **`setup.html`** (setup guide), then run:

```powershell
python selvaxa-site/build.py
```

Each source is the English page with the Arabic beside it: `data-ar="..."` holds an element's
Arabic content and `data-ar-<attr>="..."` an attribute's Arabic value (for example
`data-ar-href`, `data-ar-content`). `build.py` writes `index.html` (English) and `ar/index.html`
(Arabic, right to left), each with its own structured data (organisation, app, and the FAQ
section as an FAQPage). From `setup.html` it writes `setup/index.html` and `ar/setup/index.html`
with WebPage + VideoObject structured data. It also refreshes `sitemap.xml` with all four pages.
To add another page, add it to `PAGES` in `build.py`. Don't edit the built files by hand.

The setup guide's step times are `data-t-en` / `data-t-ar` on each step in `setup.html` (seconds;
the two videos have different timings). If the setup video is re-rendered, re-check them.

The **عربي | EN** link in the top bar goes to the other page and remembers the choice. On `/` and
`/setup/`, visitors who chose Arabic before, or whose browser is Arabic on a first visit, go to the
`/ar/` version;
`?lang=ar` or `?lang=en` in a link picks the page.

## SEO

- Titles, descriptions, headings and the FAQ name salons, barbershops and beauty parlours
  (مشاغل التجميل، الصالونات، محلات الحلاقة in Arabic).
- `canonical` plus `hreflang` links (en, ar, x-default) tie the two pages together.
- Open Graph and Twitter cards use `og-en.png` / `og-ar.png` (1200×630).
- `robots.txt` points to `sitemap.xml`.

## Files

| File | What it is |
| --- | --- |
| `page.html` | The homepage source (English + Arabic) |
| `setup.html` | The setup guide source (English + Arabic) |
| `build.py` | Builds the pages, structured data and sitemap |
| `index.html`, `ar/index.html`, `setup/index.html`, `ar/setup/index.html` | Built pages (published) |
| `styles.css` | The app's "Gold noir" glass look |
| `favicon.svg`, `logo.png` | The four-petal X mark (logo.png is the app icon, used in structured data) |
| `og-en.png`, `og-ar.png` | Link preview images |
| `media/` | The explainer video (`selvaxa-*.mp4`), the owner setup video (`setup-*.mp4`) and the vertical WhatsApp booking video (`whatsapp-*.mp4`, shown in the homepage's WhatsApp section), in English and Arabic, each with a poster image |
| `robots.txt`, `sitemap.xml` | For search engines |

To publish, copy everything except `page.html`, `setup.html` and `build.py` into the
`shijilp/selvaxa-site` repo (GitHub Pages; keep its `CNAME`).

The booking app itself stays at `book.selvaxa.com`; the footer links there for existing customers,
and "See a sample website" links to `demo.selvaxa.com`.

## Preview locally

```powershell
npx serve selvaxa-site -l 4322
```
