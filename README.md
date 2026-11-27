# Sarthak Sahoo — personal website

Built on the [Academic Pages](https://github.com/academicpages/academicpages.github.io) Jekyll template (mint theme).
Live at **https://sarthaks0812-cds.github.io**.

## Publish it

1. In the repository `sarthaks0812-cds/sarthaks0812-cds.github.io`, replace the old files with the contents of this folder. `_config.yml` must be at the top level, and the hidden `.github` folder must be included.
2. Go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**. Your old site used "Deploy from a branch", which won't build this template.
3. Push to `main`. The **Actions** tab shows the build; it takes about 2 minutes.

## Where things live

| What | File / folder |
|---|---|
| Sidebar (name, photo, bio, links), theme | `_config.yml` → `author:` and `site_theme` |
| Top menu | `_data/navigation.yml` |
| Home page text | `_pages/about.md` |
| News & Updates | `_data/news.yml` (newest first; home shows the first 15, all on `/news/`) |
| Projects page categories | `_config.yml` → `project_categories` |
| Each project page | `_projects/<project>.md` |
| Publications & Talks | `_pages/publications.md` |
| CV page | `_pages/cv.md` |
| CV PDF (Download button) | `files/Sarthak-Sahoo-CV.pdf` (replace it and keep the same name) |
| Teaching | add files to `_teaching/` (copy `_teaching/_template.md`) |
| Notes | add files to `_notes/` (copy `_notes/_template.md`) |
| Profile photo | `images/profile_sarthak.jpg` |

## Add pictures, GIFs, videos and documents to a project

1. Put pictures/GIFs in `images/projects/<project-name>/` and PDFs/PPTs in `files/projects/<project-name>/`.
2. Open `_projects/<project-name>.md`. At the top, between the `---` lines, you'll find:
   - `thumbnail:` — the picture or GIF on the project card (and at the top of the project page).
   - `gallery: []` — pictures and GIFs.
   - `videos: []` — YouTube (`youtube: VIDEO_ID`), any link (`url:`), or a small file (`file:`).
   - `documents: []` — reports, papers, slides.
   Commented example lines show the exact format. Replace `[]` with the list items.
3. Any section left as `[]` shows a "coming soon" box on the site.

GitHub rejects files over 100 MB, so put big videos on YouTube or Google Drive and link them.

## Add a note

Copy `_notes/_template.md` to a new name without the leading underscore (e.g. `_notes/state-space-models.md`), then set:

- `topic:` — Controls, Mathematics, Physics or Robotics (edit `note_topics` in `_config.yml` to add more).
- Write the note in Markdown; equations render with MathJax: `\\( ... \\)` inline, `$$ ... $$` display.
- `pdf: /files/notes/<file>.pdf` to attach a PDF; add `pdf_only: true` if there is no web version.

## Preview locally (optional)

```sh
bundle install
npm install && npm run build:js
bundle exec jekyll serve -l -H localhost
```

Then open http://localhost:4000.
