# Selvaxa home page (selvaxa.com)

The marketing home page for Selvaxa: what it does, which businesses it suits, its advantages,
and a contact email (info@finbotcloud.com), in English and Arabic. Plain static files, no build step.

The **عربي | EN** button in the top bar switches language (right to left for Arabic) and the
browser remembers the choice. Arabic browsers get Arabic first, and `?lang=ar` or `?lang=en` in a
link forces a language. Each translatable element carries its Arabic in a `data-ar="..."` attribute
next to the English.

| File | What it is |
| --- | --- |
| `index.html` | The page |
| `styles.css` | The app's "Gold noir" glass look |
| `favicon.svg` | The four-petal X mark |
| `media/` | The explainer video in English and Arabic (1080p, from `marketing/explainer-video`), plus a poster image for each. The page plays the one matching its language, and buttons under the video switch between them. |

The booking app itself stays at `book.selvaxa.com`; the footer links there for existing customers,
and "See a sample website" links to `demo.selvaxa.com`.

## Preview locally

```powershell
npx serve selvaxa-site -l 4322
```
