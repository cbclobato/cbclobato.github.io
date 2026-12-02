# Carolina Lobato — Personal Academic Website

Source code for my personal academic website, live at **[cbclobato.github.io](https://cbclobato.github.io)**.

Built with [Jekyll](https://jekyllrb.com/) and hosted on [GitHub Pages](https://pages.github.com/), customized from the [Garth](https://github.com/daviddarnes/garth) theme.

---

## Repository Structure

| Path | Purpose |
| --- | --- |
| `index.html` | **About** page (bio & portrait) |
| `projects.md` & `_data/projects.yml` | **Projects** page and structured project entries |
| `teaching.md` | **Teaching** page (course overview) |
| `publications.md` | **Publications** list |
| `cv.md` | **CV** page (embeds `assets/CV26_CL.pdf`) |
| `blog.md` & `_posts/` | **Blog** index and Markdown posts (`YYYY-MM-DD-slug.md`) |
| `gallery.md` & `_data/gallery.yml` | **Gallery** page (topic-based photo viewer & slideshow) |
| `contact.md` | **Contact** details and location map |
| `assets/` | Images, logos, PDFs, and topic photo folders (e.g., `assets/seedcon/`) |
| `_config.yml` | Site-wide Jekyll configuration, metadata, and social links |
| `_includes/` & `_layouts/` | Shared header, navigation bar, footer, and page templates |
| `_sass/` | Theme stylesheets (colors, typography, responsive layout) |

> **Navigation order:** Top-level pages are automatically listed in the navbar by `_includes/site-nav.html` according to the numeric `order:` value in each page's YAML front matter.

---

## Updating Content

- **Add a project:** Add a new entry to `_data/projects.yml` (follow the commented template at the top of the file). Set `status: ongoing` or `status: finished`, and `looking_for_students: true` whenever student positions are open.
- **Add a gallery topic:** Place images in a new folder under `assets/` (e.g., `assets/my-conference/`) and add a matching topic block to `_data/gallery.yml`.
- **Add a blog post:** Create a new Markdown file in `_posts/` named `YYYY-MM-DD-short-title.md` with `layout: post` and `title:` front matter.
- **Update the CV:** Replace or add the updated PDF in `assets/` and update the file path in `cv.md`.

---

## Local Preview

### Prerequisites
- [Ruby](https://www.ruby-lang.org/) (tested with Ruby 3.4 on Windows) and [Bundler](https://bundler.io/)
- See the [Jekyll installation guide](https://jekyllrb.com/docs/installation/) if setting up on a new machine.

### Setup & Run

1. Install dependencies (first time or after editing `Gemfile`):
   ```bash
   bundle install
   ```
2. Start the local development server with live reload:
   ```bash
   bundle exec jekyll serve --livereload
   ```
3. Open **http://127.0.0.1:4000/** in your browser. Changes to pages, posts, and `_data/` files rebuild automatically (restart the server after editing `_config.yml`).

---

## Deployment

This site is deployed automatically via **GitHub Pages** whenever changes are pushed to the `main` branch.

---

## Credits

- Theme adapted from [Garth](https://github.com/daviddarnes/garth) by David Darnes.
- Website content © Carolina Lobato.
