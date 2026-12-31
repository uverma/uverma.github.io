# Repo Rules for uverma.github.io (al-folio)
- Stay on branch `site-update`. Do not run `git push`, `git merge`, or force-push.
- Do NOT edit, reformat, or delete `_bibliography/papers.bib` or any existing paper PDFs inside `assets/pdf/`.
- Do NOT reference, expect, or link to a PDF CV file (no `Ujjwal_Verma_CV.pdf` or active `cv_pdf` download link).
- Do NOT delete or modify `CNAME`, `.nojekyll`, or unrelated existing assets/lowercase filenames.
- Preserve existing `al-folio` front matter key names in `_config.yml`, `_pages/about.md`, and `_news/` rather than guessing keys from other template versions.
- Before editing, hiding, or replacing any file under `_pages/` or `_news/`, extract ALL existing links (Markdown `[text](url)`, HTML `<a href="...">`, and relative `/assets/...` or internal page links).
- Retain every existing external and internal link—either inline where the text remains, or moved to the corresponding section of `_pages/research.md`, `_pages/service.md`, or `_news/`—without dropping URLs (e.g., Ph.D. advisor webpages, ISCA Young Scientist Award news, press features, workshop links, collaborator pages).
- Do NOT delete older `_news/` files that contain milestone or press links unless their exact URLs have been migrated into another page.
- After each edit, output a concise summary of changed files plus a table mapping `Link Text | Original URL | New File/Location` so no links are missed. Do not commit unless asked.