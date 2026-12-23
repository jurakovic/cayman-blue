---
layout: default
title: Docs
description: A docs page with a table of contents and an edit link
toc: true
show_edit_link: true
---

```yaml
toc: true
show_edit_link: true
```

On a wide screen, the list of sections is in a column next to the text. On a narrower one it is in a box above the text. See also [setup](./setup.html).

## Getting started

Add the theme to the site's `_config.yml`:

```yaml
remote_theme: jurakovic/cayman-blue
plugins:
  - jekyll-remote-theme
  - jekyll-seo-tag
```

Then push, and GitHub Pages builds the site. This paragraph and the ones below are filler, long enough to make the page scroll, so that the highlighting of the current section can be seen.

A theme takes care of the look of a site: its colors, fonts, spacing and the layout of its pages. The content stays in plain Markdown files, which are easy to write and review.

### Requirements

- A repository on GitHub
- GitHub Pages turned on for it
- A `_config.yml` in the published folder

## Configuration

Options are set in `_config.yml` for the whole site, and some of them also in the front matter of a page, which wins over the site's setting.

### Site options

The navigation, the footer links, the dark theme and the targets of links belong to the whole site.

### Page options

The header, the footer, the top bar, the table of contents, the edit link and the copy button can each be turned on or off for one page.

## Writing content

Use `##` and `###` headings for sections, as only those are listed on the side. Keep paragraphs short.

### Code blocks

Each code block has a copy button.

```bash
bundle exec jekyll serve
```

### Links

A [link to another site](https://jekyllrb.com) opens in a new tab, and a [link within this site](../markdown.html) in the same one.

## Troubleshooting

If a change doesn't show, check the latest Pages build of the repository and reload the page without the cache.

## License

The theme is released under CC0 1.0.
