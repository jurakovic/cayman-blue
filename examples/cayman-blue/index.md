---
layout: default
title: "The Cayman Blue theme"
description: "Cayman theme fork used for my GitHub Pages sites"
show_top_bar: false
---

<p><small>Example: <a href="https://github.com/jurakovic/cayman-blue/blob/d5065466323ba246b30085c401493cacbc482316/README.md">cayman-blue/README.md</a>. As it is; <a href="index-new.html">see it with the new options</a> · <a href="../">all examples</a></small></p>

# The Cayman Blue theme

> Main [README](https://github.com/jurakovic/cayman-blue/blob/master/README.md) is in master branch.

Cayman Blue is a fork of [Cayman](https://github.com/pages-themes/cayman) Jekyll theme for GitHub Pages.

It is custom theme used for some of the [jurakovic.github.io](https://jurakovic.github.io) pages. Currently it's not made for general use.  

Key differences ([compare](https://github.com/jurakovic/cayman-blue/compare/master...jurakovic:cayman-blue:cayman-blue?expand=1)):

- fixed Google Analytics scripts
- changed style (colors, fonts, sizes, paddings etc.)
- changed `<title>` tag (page and site title, without repository description)
- added favicon (non-customizable)
- changed footer content (the links are configurable)
- added print styles (light colors, no header background, buttons or footer, code that wraps)
- added new configuration options (see below)
- added a layout for landing pages (see [below](#landing-page))

### Configuration Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `show_header` | Boolean | `true` | Controls visibility of the page header. Has no effect on a [landing page](#landing-page) |
| `show_footer` | Boolean | `true` | Controls visibility of the page footer |
| `show_top_bar` | Boolean | `false` | Replaces the page header and footer with a slim bar with the site's title and the `nav` links, a left-aligned page title below it (hidden by `show_header: false`; the bar stays) and a one-row footer. On a [landing page](#landing-page), the bar is at the top of the hero, which has the title |
| `nav` | Array | `[]` | The links in the top bar, on narrow screens in a menu, each with a `title` and a `url` (see the example below). The link to the current page is highlighted, and so is that to a section, such as `/docs/`, on the pages below it |
| `toc` | Boolean | `false` | Shows "On this page", a list of links to the page's `h2` and `h3` headings, and a "Back to top" link. On wide screens they are in a column next to the text, which stays in view and highlights the current section; on others the list is in a box above the text, closed at first, and the link is below the text. Also adds a link to each heading, shown on hover. A page without `h2` and `h3` headings has none of these |
| `show_edit_link` | Boolean | `false` | Shows an "Edit this page" link, to the page's source file on GitHub (see below), below the text or, if there is a column with the table of contents, in that column |
| `show_copy_button` | Boolean | `true` | Controls visibility of the copy button on code blocks. Browsers allow copying only on `https` sites and `localhost`, so elsewhere there is none |
| `dark_theme` | Boolean | `false` | Enables a dark theme and a button in the footer, or in the top bar if there is one, that switches between light, dark and auto (the system's setting); the top bar's menu on narrow screens has a button for each of them too |
| `footer_links` | Array | "Projects" and "GitHub" | The links in the footer, each with a `title` and a `url` (see the example below); `[]` shows none |
| `target_blank` | Array | `[]` | Controls which links open in new tab* (`target="_blank"`). Values: `header` (with the top bar and a landing page's hero), `main` (with the "Edit this page" link), `footer` |

> \* Links that point to the same host will always open in the same tab, as do `mailto:`, `tel:` and other non-web links

`show_header`, `show_footer`, `show_top_bar`, `toc`, `show_edit_link` and `show_copy_button` can also be set in a page's front matter, for that page only.

The footer of a page with a top bar also has a copyright line, with the site's `author` (its `name`, if it's a map), or the repository's owner if there is none.

The "Edit this page" link leads to the page's file in the branch and folder that GitHub Pages publishes the site from, which are in `site.github` there; without them there is no link. If the source is elsewhere, as with a built site that is published from a branch of its own, set `source` in `_config.yml`; a site built without the `jekyll-github-metadata` plugin needs `repository_url` too:

```
github:
  repository_url: https://github.com/me/my-site
  source:
    branch: main
    path: /docs
```

The dark theme changes only the theme's own colors. For the colors a site adds, use the custom properties of [`_sass/colors.scss`](https://github.com/jurakovic/cayman-blue/blob/d5065466323ba246b30085c401493cacbc482316/_sass/colors.scss), which have a value for each theme, or set dark ones the way the theme does:

```css
.note {
  color: var(--text-color);
  background-color: #fff4d6;
}

@media screen {
  :root[data-theme="dark"] .note {
    background-color: #4a3a10;
  }
}

@media screen and (prefers-color-scheme: dark) {
  :root[data-theme="auto"] .note {
    background-color: #4a3a10;
  }
}
```

#### Example Configuration

```
title: My Site
description: My site description
remote_theme: jurakovic/cayman-blue
show_header: true
show_footer: true
show_top_bar: true
nav:
  - title: Home
    url: /
  - title: Docs
    url: /docs/
toc: true
show_edit_link: true
show_copy_button: true
dark_theme: true
footer_links:
  - title: Changelog
    url: /changelog.html
  - title: GitHub
    url: https://github.com/me/my-site
target_blank: [main, footer]
```

### Landing Page

A project's start page can have a hero in place of the page header: a left-aligned title and tagline, the `title` and `description` of the page or the site, with buttons and a row with the version, the license and the last update below them. A page gets it with `layout: landing` in its front matter:

```
---
layout: landing
title: My Project
description: What it does, in a sentence
---
```

The hero is there also with `show_header: false`. The rest of the page is the same as in the `default` layout, with the same options.

The buttons are "View on GitHub", if the site is that of a project, and "Download .zip", if `show_downloads` is `true` in `_config.yml`.

The version is the tag of the repository's latest release, and the license is the one GitHub recognizes in the repository; one that isn't there is left out. The last update is the time of the site's last build, which on GitHub Pages is that of the last push to its branch. It's shown as "2 days ago", or without JavaScript as a date.

The links of the buttons, the version and the license come from `site.github`, which GitHub Pages sets. A site built without the `jekyll-github-metadata` plugin has only the last update, unless it sets the values itself:

```
github:
  is_project_page: true
  repository_url: https://github.com/me/my-project
  zip_url: https://github.com/me/my-project/zipball/main
  latest_release:
    tag_name: v1.4.0
  license:
    spdx_id: MIT
```

The page can also have cards with the project's features, at the lower edge of the hero. They are listed under `features`, each with a `title` and a `text`, both plain text, and an optional `icon`, one of the names in [`_includes/icon.html`](https://github.com/jurakovic/cayman-blue/blob/d5065466323ba246b30085c401493cacbc482316/_includes/icon.html):

```
---
layout: landing
features:
  - title: Fast
    text: Starts before you notice
    icon: bolt
  - title: Configurable
    text: Every option in one file
    icon: sliders
---
```

For an index page that GitHub Pages makes from a `README.md` without front matter, set the layout, and any `features`, in `_config.yml`:

```
defaults:
  - scope:
      path: README.md
    values:
      layout: landing
```
