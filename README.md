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

### Configuration Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `show_header` | Boolean | `true` | Controls visibility of the page header |
| `show_footer` | Boolean | `true` | Controls visibility of the page footer |
| `show_copy_button` | Boolean | `true` | Controls visibility of the copy button on code blocks. Browsers allow copying only on `https` sites and `localhost`, so elsewhere there is none |
| `dark_theme` | Boolean | `false` | Enables a dark theme and a button in the footer that switches between light, dark and auto (the system's setting) |
| `footer_links` | Array | "Projects" and "GitHub" | The links in the footer, each with a `title` and a `url` (see the example below); `[]` shows none |
| `target_blank` | Array | `[]` | Controls which links open in new tab* (`target="_blank"`). Values: `header`, `main`, `footer` |

> \* Links that point to the same host will always open in the same tab, as do `mailto:`, `tel:` and other non-web links

`show_header`, `show_footer` and `show_copy_button` can also be set in a page's front matter, for that page only.

The dark theme changes only the theme's own colors. For the colors a site adds, use the custom properties of [`_sass/colors.scss`](_sass/colors.scss), which have a value for each theme, or set dark ones the way the theme does:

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
show_copy_button: true
dark_theme: true
footer_links:
  - title: Changelog
    url: /changelog.html
  - title: GitHub
    url: https://github.com/me/my-site
target_blank: [main, footer]
```
