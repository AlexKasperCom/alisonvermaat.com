# alisonvermaat.com

Source for **[alisonvermaat.com](https://alisonvermaat.com)**, the website of Montréal hairstylist **Alison Vermaat**. It's a small static site in English, French and German, hosted on GitHub Pages.

---

## 📁 Project structure

```
alisonvermaat.com/
  content/                 # Page copy in Markdown (reference text, not built)
    index.md               # Home page (EN)
    about.md               # About page (EN)
    fr/index.md, fr/about.md
    de/index.md, de/about.md
    media.yml              # Index of site images and their metadata
  docs/                    # The live website, published by GitHub Pages
    index.html             # Home (EN)
    about.html             # About (EN)
    fr/                    # French pages (index.html, about.html)
    de/                    # German pages (index.html, about.html)
    404.html               # Trilingual "page not found" page
    CNAME                  # Custom domain: alisonvermaat.com
    assets/
      styles.css           # Shared stylesheet
      alison-vermaat.vcf   # Downloadable contact card
      images/              # Portraits, favicons/icons, Open Graph image
  README.md
```

---

## ✏️ How the site is edited

There is **no build step**. The HTML in `docs/` is written and maintained by hand.

The Markdown files in `content/` hold the same text as the pages. They're kept as a readable record of the copy, but **changing them does not change the website**. To update the site:

1. Edit the page in `docs/` (and its FR/DE versions if the text appears there too).
2. Update the matching file in `content/` so the copy stays in sync.
3. Commit and push to `main`. GitHub Pages republishes within a minute or two.

```
git add .
git commit -m "Describe the change"
git push
```

---

## 🖼 Images

- Web-ready images live in `docs/assets/images/`. Don't commit large originals (TIFFs, RAW files).
- `content/media.yml` lists each image with its alt text, caption, date, location and role (hero, about page, nav, head, …). File paths in it are relative to `docs/`.
- The HTML references images by path directly; `media.yml` is documentation and isn't read by the pages.
- `ogImage_1200_630.jpg` is the social-sharing preview image (Open Graph).

---

## 🌐 Languages

- English pages are at the root of `docs/`, French under `docs/fr/`, German under `docs/de/`.
- Pages point to their translations with `hreflang` tags and have an EN / FR / DE switcher in the header.
- On the English home page, a script picks a language from the visitor's browser on first visit and remembers it in a `lang_pref` cookie (one year). Clicking a language link updates that cookie.
- `404.html` contains the message in all three languages, shows the one matching the browser, and has its own switcher.

---

## 🔎 SEO and tracking

- Canonical URLs: `https://alisonvermaat.com/`, `/fr/`, `/de/` for the home pages and `/about.html`, `/fr/about.html`, `/de/about.html` for About. Every page's `<link rel="canonical">` and `og:url` point to itself.
- Every page lists all three languages plus `x-default` (English) as `hreflang` alternates. `docs/sitemap.xml` lists the same alternates, and `docs/robots.txt` points to the sitemap. Update all three places when you add a page.
- Each page has its own title and meta description, Open Graph and Twitter tags (with `og:locale` and `og:locale:alternate`), and a JSON-LD `@graph` in its language (`WebSite`, `WebPage`/`AboutPage`, `Person`; home pages also have `HairSalon`).
- Image alt text is translated per language; `content/media.yml` holds the alt text in each language.
- `404.html` is `noindex` and is not in the sitemap.
- Google Tag Manager (`GTM-ML8NBLZ9`) is installed on every page except the 404.
- The hero portrait is served as WebP (`alison-headshot.webp`) with a JPEG fallback (`alison-headshot.jpg`); keep new images small (well under 200 KB).

---

## 🚀 Hosting

- GitHub Pages, publishing the `docs/` folder of the `main` branch.
- Custom domain `alisonvermaat.com` (set in `docs/CNAME`); `www.alisonvermaat.com` redirects to it. HTTPS is enforced.
- Bookings go through Square; the booking links are in the page HTML.
