# miguelcr.name-chipawak

Personal website for Miguel Carlos Recinos, built with Chipāwak.

All three pages are authored in English (`en`), Spanish (`es`), and Japanese (`ja`).
Select a language with the page controls or `/?lang=en`, `/?lang=es`, and `/?lang=ja`.

## Run locally

With Chipāwak installed, run from this repository:

```sh
chipawak --site .
```

Or use the sibling source checkout:

```sh
cargo run --release --locked --manifest-path ../chipawak/Cargo.toml -- --site "$PWD"
```

Open http://127.0.0.1:3000/. Restart the server after editing site files.

`site.toml` configures the site; `pages/` contains page layouts and translations,
`templates/` holds the shared shell, and `public/` contains styles.

## Content

The pages are `/` (home), `/about/`, and `/projects/`. Each directory under
`pages/` has `en.html`, `es.html`, and `ja.html` translations, a shared
`layout.html`, and titles in `page.toml`. Keep the same definition keys across
translations. Use `cw-a` links to preserve the reader’s language between pages.
The site uses system fonts and works without JavaScript. Chipāwak adds a small
script for navigation without full page reloads in supported browsers. Set
`navigation = false` in `site.toml` to disable this behavior.

The appearance controls offer System, Light, and Dark themes.
`show_system_theme = true` enables the System option, which clears a saved theme
override and follows the device’s preference.

The site introduces personal interests and two projects:
[metamod-sdk-rs](https://github.com/MiguelX413/metamod-sdk-rs) and
[Ogre](https://github.com/MiguelX413/ogre). Update all three translations when
changing the copy. The public footer has no CMS credit.

`base_url` is set to `https://miguelcr.name` for sitemap, robots, and link-preview URLs.
This repository contains site content; it requires the Chipāwak server to run.

## Optional Japanese readings

Japanese kanji in page content, headings, and shared Japanese labels use
`<cw-ruby reading="…" optional>…</cw-ruby>`. Use the Japanese language menu to
choose readings, or open `?lang=ja&ruby=on` / `?lang=ja&ruby=off` on any page.
Chipāwak remembers the reading preference and carries it between page links.
When adding Japanese text, include optional readings for kanji and keep URLs
and HTML attributes unchanged.

Keep okurigana and katakana outside ruby. Annotate only the kanji portion of
Japanese words; leave English names and technical terms without ruby.


Miguel’s name keeps always-visible katakana readings in the Japanese content,
header, and footer. Other English terms have no ruby.

## Link previews

Requires Chipāwak with server-rendered link preview support (commit `6049ce9`
or later). Each translation in `pages/*/page.toml` supplies a plain-text
`description`, `image`, and translated `image_alt`. Keep descriptions free of
ruby markup. Chipāwak renders the sharing metadata automatically; the shell
does not need manual Open Graph tags.

`public/social-preview.png` is a 1200 × 630 PNG using the MCR logo, shared by all
pages. The SVG and ICO favicons and Apple touch icon remain separate assets.

Rebuild or upgrade Chipāwak and restart it after updating the site. The latest
engine also accepts unrelated query parameters, so shared links with tracking
parameters need no site-specific changes.
