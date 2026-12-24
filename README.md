# ezselyszovat13.github.io

Personal portfolio and CV site of **Ézsely Szovát**, Senior Backend Developer.

**Live site:** https://ezselyszovat13.github.io/

A single-page static website, served by GitHub Pages, with:

- **About**: a short introduction
- **Skills**: languages, frameworks and tools, grouped by domain
- **Experience**: certifications, work history and education
- **Projects**: cards linking to personal projects (live deployments where available, otherwise the GitHub repo)
- **Contact**: email, phone, LinkedIn and GitHub, plus a downloadable PDF CV

There is no build step or framework: just HTML and CSS, with Font Awesome loaded from a CDN.

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` | The whole site: content, SEO meta tags, Open Graph / Twitter cards and JSON-LD structured data |
| `style.css` | All styling |
| `img/` | Portrait photos, certification badges and other images |
| `ezsely_szovat_cv.pdf` | The CV offered for download on the site |
| `gen_cv.py` | Script that generates the PDF CV with ReportLab |
| `sitemap.xml`, `robots.txt` | Search engine indexing |
| `googlea0dc148d2f9fe73e.html` | Google Search Console ownership verification (do not delete) |

## Running locally

Open `index.html` in a browser, or serve the folder so relative paths behave exactly like on GitHub Pages:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Regenerating the PDF CV

The CV content lives in `gen_cv.py` itself, separate from `index.html`. When you change experience, certifications or skills, update both.

```bash
pip install reportlab
python3 gen_cv.py ezsely_szovat_cv.pdf
```

Notes:

- Pass the output path as an argument. Without one, the script writes to a hard-coded Windows path.
- The script uses Arial from `C:/Windows/Fonts` and falls back to Helvetica on other systems, so the output looks slightly different off Windows.
- It reports the final vertical position. A negative value means the content overflowed the single A4 page.

## Deployment

The repository is a GitHub Pages user site: anything pushed to `master` goes live at https://ezselyszovat13.github.io/ within a minute or two.

After a meaningful content change, also bump `<lastmod>` in `sitemap.xml`.
