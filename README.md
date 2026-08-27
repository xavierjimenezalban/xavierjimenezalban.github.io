# xavierjimenezalban.github.io

Personal academic site of Xavier Jiménez Albán, published with GitHub Pages at
<https://xavierjimenezalban.github.io>.

Built with Jekyll on a stripped-down fork of the
[academicpages](https://github.com/academicpages/academicpages.github.io) template
(itself a fork of [Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes)).

## Structure

| Path | What lives there |
| --- | --- |
| `_pages/` | About (`/`), CV, Publications, Teaching, Sitemap, 404 |
| `_publications/` | One Markdown file per paper |
| `_teaching/` | One Markdown file per course taught |
| `_data/navigation.yml` | The top navigation bar |
| `_data/ui-text.yml` | Interface strings, per locale |
| `_layouts/`, `_includes/`, `_sass/` | Theme templates and styles |
| `assets/` | Compiled CSS/JS, web fonts |
| `images/` | Profile photo, favicons, Open Graph image |

Site-wide settings (title, author profile links, SEO) live in `_config.yml`.

## Running it locally

```bash
bundle install
bundle exec jekyll serve   # http://localhost:4000
```

`_config.dev.yml` holds local overrides:

```bash
bundle exec jekyll serve --config _config.yml,_config.dev.yml
```

## Rebuilding the JavaScript bundle

`assets/js/main.min.js` is generated from `assets/js/_main.js` and the files in
`assets/js/plugins/`. After editing either, run:

```bash
npm install
npm run build:js
```

## License

Theme code is MIT licensed — see `LICENSE`. Site content is © Xavier Jiménez Albán.
