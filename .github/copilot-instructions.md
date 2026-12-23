# Repository instructions for uverma.github.io

- Stack: Jekyll with the al-folio theme. Default branch: main.
- Do not edit or delete `.github/workflows/`, `CNAME` (if present), `.nojekyll`, or the `gh-pages` branch.
- Preserve existing YAML frontmatter keys, lowercase filenames/permalinks, and BibTeX citation keys.
- Content locations:
  - Homepage bio and affiliation: `_pages/about.md`
  - Top navigation bar items: controlled via `nav:` and `nav_order:` in `_pages/` (and check `_config.yml` / `_includes/header.*` if customized)
  - News announcements: `_news/` (Markdown with YAML frontmatter: `layout: post`, `date: YYYY-MM-DD`)
  - Publications: `_bibliography/papers.bib`
  - Site metadata and links: `_config.yml` (and `_data/socials.yml` if present)
- Top navigation bar preference: keep "people" and "submenus" hidden (`nav: false`), while keeping other top-level navigation pages unchanged unless requested.
- Profile details:
  - Name: Ujjwal Verma
  - Affiliation: Associate Professor, Department of Electronics and Communication Engineering, National Institute of Technology (NIT) Patna, (previously at Manipal Institute of Technology / MAHE, 2014–2026)
  - Email: ujjwal.ec@nitp.ac.in