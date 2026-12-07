# miguelcr.name

Miguel Carlos Recinos’s personal site, built with Chipāwak. Home, About, and
Projects are available in English, Spanish, and Japanese.

## Run

Requires Chipāwak commit `e2782d9` or later. From this directory:

```sh
chipawak --site .
```

Or build and run the sibling checkout:

```sh
cargo run --release --locked --manifest-path ../chipawak/Cargo.toml -- --site "$PWD"
```

Open http://127.0.0.1:3000/. Restart after changing content or configuration.
The configured `[::]:3000` address listens on all IPv6 interfaces and also IPv4
on Linux when `net.ipv6.bindv6only=0`.

## Editing

Each directory under `pages/` contains a shared `layout.html`, titles and sharing
metadata in `page.toml`, and translations in `en.html`, `es.html`, and `ja.html`.
Keep definition keys consistent across translations. Use `cw-a` for internal
links so language and reading preferences carry between pages.

`templates/shell.html` holds the shared header and footer. Styles, icons, and the
MCR preview image live in `public/`.

Japanese kanji use optional `<cw-ruby reading="…" optional>…</cw-ruby>` readings.
Keep okurigana and katakana outside ruby. Only Miguel’s name has always-visible
readings; other English names and terms have none. Use the language menu or
`?lang=ja&ruby=on` / `?lang=ja&ruby=off` to toggle optional readings.

## Settings

`site.toml` sets the public origin to `https://miguelcr.name` and enables the
System theme option. Chipāwak adds progressive navigation by default; set
`navigation = false` to disable it. The site works without JavaScript.

Each translation has a `social_title`, `description`, and `image_alt`.
`preview_image` supplies the shared MCR logo. A page’s first content image takes
precedence over this fallback; update its `image_alt` too, or set an explicit
`image` to keep the logo. Chipāwak generates sharing tags, language alternates,
the sitemap, and robots.txt.
