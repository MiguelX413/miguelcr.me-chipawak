# miguelcr.me-chipawak

A Chipāwak site copied from the `chipawak/example-site` Paper & Ink example.

## Run locally

With Chipāwak installed, run from this repository:

```sh
chipawak --site .
```

Or use the sibling source checkout:

```sh
cargo run --locked --manifest-path ../chipawak/Cargo.toml -- --site "$PWD"
```

Open http://127.0.0.1:3000/. Restart the server after editing site files.

`site.toml` configures the site; `pages/` contains page layouts and translations,
`templates/` holds the shared shell, and `public/` contains styles and fonts.
