## Why

The resume links claude-plugins to its GitHub repo, where it should link to its project page. The page does not
exist: commit 3fc4e5d3 added claude-plugins to `resume.yaml` and `resume.fr.yaml` with the repo URL, and no entry in
`src/content/projects/`. The other way to read it (an external project page) fails too: the repo has no homepage and
no GitHub Pages site.

## What Changes

- Add a claude-plugins project page, in English and French, listed first like on the resume.
- Point the claude-plugins resume entry to that page: `/projects/claude-plugins/` in English,
  `/fr/projects/claude-plugins/` in French. The web resume keeps these site paths; the print pages turn them into
  full `https://rlemaitre.com/...` URLs, since a PDF has no site to be relative to. The page links to the repo.
- Reprint the resume PDFs.

## Impact

- `src/content/projects/claude-plugins.md`, `src/content/projects/fr/claude-plugins.md`
- `src/content/resume.yaml`, `src/content/resume.fr.yaml`, the PDFs in `public/`
- `src/content.config.ts`: a resume project `url` may be a site path
- `src/components/ResumePrint.astro`: makes project links absolute
