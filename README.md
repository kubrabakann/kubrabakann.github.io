# kubrabakann.github.io

Personal website of **Kubra Bakan** — Computational Designer & Architect.

Live site: https://kubrabakann.github.io/

## Theme
Inspired by parametric architecture: warm cream, terracotta and burgundy tones, with a parametric canopy cover image. Built with **Tailwind CSS** (compiled via Tailwind CLI) and fully responsive.

## Sections
- About
- Expertise
- Experience (including signature structural steel & façade projects)
- Education
- Research & Projects (M.Sc. thesis, publications, honours, volunteering)
- FAQ / Quick answers
- Contact

## SEO / GEO
- Semantic HTML, canonical URL, Open Graph & Twitter meta tags
- JSON-LD structured data: Person, WebSite, ProfilePage, ScholarlyArticle, Thesis, FAQPage
- `robots.txt`, `sitemap.xml`
- `llms.txt` for AI / generative search engines

## Links
- LinkedIn: https://www.linkedin.com/in/kubrabakann/
- GitHub: https://github.com/kubrabakann
- Thesis: https://polen.itu.edu.tr/items/920ff531-a347-4ef7-bf59-fdb90c8b561a
- Article: https://doi.org/10.58278/0.2025.73

## Local development
Tailwind source: `src/input.css` + `tailwind.config.js`.
Build CSS:
```
tailwindcss -c tailwind.config.js -i src/input.css -o styles.css --minify
```
Serve locally with any static server (e.g. `serve.ps1` on Windows).
