# Editing the website

With Ruby and Bundler installed, run `bundle install` once. Run `bundle exec jekyll serve` from the repository root and visit http://127.0.0.1:4000/. Restart after changing `_config.yml`.

- Edit the bio, publications, experience, and photos in `index.html`.
- Edit early projects in `_data/early_projects.yml`.
- The navigation and footer live in `_layouts/profile.html`. The stylesheet and local media live in `assets/arshi/`.
- Replace `assets/arshi/Kianoush_Arshi_CV.pdf` and refresh the phone previews with `pdftoppm -scale-to 1800 -png assets/arshi/Kianoush_Arshi_CV.pdf assets/arshi/cv`. Update `cv.html` if the page count changes.

## Writing a post

Create `_posts/YYYY-MM-DD-short-title.md` with the publication date in its filename. The two 2018 theme examples are excluded. Use a short opening paragraph for the blog index.

```markdown
---
title: "Your title"
description: "A short description for search engines."
---

Opening paragraph.

The rest of the post goes here.
```

For unpublished drafts, use `_drafts/short-title.md` and preview with `bundle exec jekyll serve --drafts`. Keep private drafts out of Git because this repository is public.
