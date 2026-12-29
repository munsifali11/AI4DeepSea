# AI4DeepSea — Complete Jekyll website

Live project-site target: https://munsifali11.github.io/AI4DeepSea/

## Deploy to GitHub Pages

1. Extract this ZIP.
2. Copy **all contents inside this folder** into the root of the GitHub repository `munsifali11/AI4DeepSea`.
3. Commit and push to the `main` branch.
4. In GitHub, open **Settings → Pages** and set the source to **GitHub Actions**.
5. Open **Actions** and wait for `Deploy Jekyll site to GitHub Pages` to finish successfully.
6. Visit the site and hard-refresh (`Ctrl+F5`).

The project is configured for a GitHub Pages project site with `url: https://munsifali11.github.io` and `baseurl: /AI4DeepSea`. All local links and images use Jekyll's `relative_url` filter.

## Pages and shared design

- `index.html` — homepage and project overview.
- `platforms.html` — all research platforms.
- `news.html` — curated project news cards rendered from `_data/news.yml`.
- `blog.html` — complete archive of research articles from `_posts/`.
- `post.html` — legacy directory URL that points visitors to the Posts archive.
- `_layouts/post.html` — shared template used to render each individual research article.
- `_layouts/default.html` — one shared site shell.
- `_includes/head.html`, `header.html`, `footer.html` — shared metadata and navigation.
- `_layouts/post.html` — one consistent formatted article template.
- `assets/css/site.css` — shared responsive design system for every page.

## Edit content

| Content | Edit this file |
|---|---|
| About / hero | `_data/about.yml` |
| Platforms | `_data/platforms.yml` |
| News cards | `_data/news.yml` |
| Team | `_data/team.yml` |
| Publications | `_data/publications.yml` |
| Research articles | Markdown files in `_posts/` |
| Images | `assets/images/` |
| Site-wide styling | `assets/css/site.css` |

## Add a research article

Create a file named `_posts/YYYY-MM-DD-your-article.md`:

```yaml
---
layout: post
title: "Your article title"
date: 2027-01-15
author: "Author name"
category: "Research"
permalink: /posts/your-article/
image: "/assets/images/your-image.webp"
excerpt: "A concise summary of the article."
---
Your article content in Markdown.

## Section heading

Add paragraphs, lists, images, links and references.
```

Use the same `/posts/your-article/` URL in `_data/news.yml` if the article is also featured as a news item.

## Design

The site uses one consistent layout, header, footer, typography, colour palette and responsive CSS across all pages. Change `assets/css/site.css` to adjust the visual design globally.
# AI4DeepSea
# AI4DeepSea
# AI4DeepSea
# AI4DeepSea
