# Repository instructions for uverma.github.io

- Stack: Jekyll with the al-folio theme. Default branch: main.
- Never edit or delete `.github/workflows/`, `CNAME` (if present), `.nojekyll`, or the `gh-pages` branch.
- Preserve existing YAML frontmatter keys, lowercase filenames/permalinks, and BibTeX citation keys.
- Content locations:
  - Homepage bio and affiliation: `_pages/about.md`
  - News announcements: `_news/` (Markdown with YAML frontmatter: `layout: post`, `date: YYYY-MM-DD`)
  - Publications: `_bibliography/papers.bib` (layout controlled by `_pages/publications.md`)
  - Site metadata and links: `_config.yml` (and `_data/socials.yml` if present)
- Profile updates to keep consistent:
  - Name: Ujjwal Verma
  - Affiliation: Associate Professor, Department of Electronics and Communication Engineering, National Institute of Technology (NIT) Patna  (previously at Manipal Institute of Technology / MAHE, 2014–2026)
  - Email: ujjwal.ec@nitp.ac.in
  - Research focus: Computer Vision, Machine Learning, and Remote Sensing / Earth Observation (SAR, Optical, hyperspectral, and UAV aerial imagery; Few-Shot and Self-Supervised Learning; Geospatial Foundation Models)
  - Open roles: Recruiting Master's and PhD students in computer vision for remote sensing