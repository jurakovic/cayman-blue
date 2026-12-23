---
layout: landing
title: Cayman Blue
description: A clean, responsive theme for GitHub Pages, with a dark mode
features:
  - title: Dark mode
    text: Light, dark or the system's setting, kept between visits
    icon: dark
  - title: Docs pages
    text: A table of contents, heading links and an edit link
    icon: file
  - title: Configurable
    text: Options for the whole site, or for one page
    icon: code
---

## Real docs

[Examples](./examples/) has the READMEs and other docs of projects that use the theme.

## Demo pages

Each page shows a different configuration. The options it sets are at the top of the page.

| Page | Layout | What it shows |
|:-----|:-------|:--------------|
| [Home](./) | `landing` | Hero with buttons, facts and feature cards, under the top bar |
| [Docs](./docs/) | `default` | Top bar, table of contents, edit link |
| [Docs: setup](./docs/setup.html) | `default` | A page inside a section, with the section highlighted in the top bar |
| [Markdown](./markdown.html) | `default` | Headings, lists, tables, quotes, code and images |
| [Classic](./classic.html) | `default` | The big page header, without the top bar |
| [Bare](./bare.html) | `default` | No header, no footer, no top bar |
| [No copy buttons](./no-copy.html) | `default` | Code blocks without the copy button, page title hidden |
| [Plain landing](./landing-plain.html) | `landing` | Hero without the top bar and without feature cards |

## Options for the whole site

These can't differ between pages, so all pages here share them:

```yaml
show_top_bar: true      # a page can override it
show_downloads: true
dark_theme: true
target_blank: [header, main, footer]
nav:
  - title: Docs
    url: /docs/
footer_links:
  - title: Projects
    url: https://jurakovic.github.io
```

The theme itself is pinned to a commit:

```yaml
remote_theme: jurakovic/cayman-blue@1780b9da0408a68eca9ac83b47f69fb5095a392a
```
