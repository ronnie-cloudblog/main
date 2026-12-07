# ronniebailey.cloud blog

Jekyll site for GitHub Pages.

- New essay: add `_posts/YYYY-MM-DD-short-name.md` with `title`, `date` and `summary` at the top. The newest post leads the front page.
- New guide: add `_guides/short-name.html`. Set `section` to records, government, footprint or breach, and `order` to its place in that section.
- Link to a guide: `{{ '/your-reports/short-name/' | relative_url }}`
- Link to an essay: `{{ site.baseurl }}{% post_url YYYY-MM-DD-short-name %}`
