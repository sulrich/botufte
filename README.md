# botufte

a lightweight hugo theme — a mashup of the [loveit](https://hugoloveit.com) layout
and classical [tufte](https://edwardtufte.github.io/tufte-css/) margin notes.

- clean paginated lists; commingled home stream (posts + til + links) with
  weight-based pinning
- tufte margin **sidenotes / marginnotes / margin figures** with captions
  (css counters + a checkbox toggle — no heavy js)
- left-rail **table of contents** with scrollspy (opt-in per page)
- **dark mode**, lunr **search**, chroma syntax highlighting, mermaid (lazy,
  only on diagram pages), rss + json feeds
- self-hosted **iA Writer Duo** font; inline-svg icons for ui chrome
- social icons via **font awesome** (loaded from cdnjs with SRI — the theme's one
  external request; pin/bump the version in `layouts/_partials/head/link.html`)
- a small, js-light **404 page** (`layouts/404.html`); hosts like cloudflare
  pages serve it with a real 404 status for unknown paths
- **no node build**. requires **hugo extended** ≥ 0.169.0 (for fingerprinting
  and `.RawSummary`).

## css is precompiled — no sass at site-build time

the stylesheet is authored in `assets/css/*.scss` but the theme commits the
**compiled** `assets/css/style.css`. hugo just fingerprints that file, so a site
consuming this theme (e.g. on cloudflare pages) needs **no sass toolchain** and
sees no libsass/dartsass deprecation warnings.

after editing any `.scss`, regenerate the committed css:

```sh
make css          # compile assets/css/style.scss -> assets/css/style.css
make watch        # recompile on change while developing
```

to keep the committed css automatically in sync on every commit:

```sh
make hooks        # sets core.hooksPath=.githooks (pre-commit recompiles + stages style.css)
```

`sass` here is [dart sass](https://sass-lang.com/dart-sass/) — `brew install
sass/sass/sass` or `npm i -g sass`. it's only needed to *author* the theme, never
to *build a site* with it.

## use it in a site

as a submodule (recommended):

```sh
git submodule add https://github.com/<you>/botufte.git themes/botufte
```

then set `theme = "botufte"` in your site config. cloudflare pages clones
submodules automatically.

## authoring notes

- **sidenotes / margin notes**
  ```
  a claim.{{</* sidenote */>}}an aside, auto-numbered, in the margin.{{</* /sidenote */>}}
  some text.{{</* marginnote */>}}an unnumbered aside.{{</* /marginnote */>}}
  ```
  markdown footnotes (`[^1]`) are auto-converted into sidenotes too.
- **margin figure:** `{{</* image src="..." caption="..." margin="true" */>}}`
- **table of contents:** off by default; enable per page with `toc: true` (or the
  loveit map form `toc: {enable: true}`) in front matter. requires headings.
- **trip reports:** `type: trip` pages with a route map, per-day sections, photo
  strips + lightbox and strava cards. start one with `hugo new content
  travel/<trip> --kind trip`. see [docs/trip-reports.md](docs/trip-reports.md).
- **media pages:** a year page at `content/media/<year>/_index.md` lists that year's
  movies and tv with `{{</* media-list kind="movie" */>}}` / `kind="series"`, around
  whatever else you write there. it picks up pages with a `media:` front matter block
  (`kind`, and optionally `rating` or `status`) and uses `description` as the snippet.
- **mermaid:** fenced ` ```mermaid ` code blocks; the runtime loads lazily and only
  on pages that contain a diagram.
- **font:** swap the woff2 in `static/fonts/` and update the `@font-face` blocks +
  `--font-body` in `assets/css/_base.scss`, then `make css`.

## config the theme reads

`params.home.profile`, `params.home.posts.sections`, `params.social` (see
[social links](#social-links) below), `params.search.enable`,
`params.page.toc.enable`, `params.footer`, `params.author`, `params.dateFormat`,
and `[menu.main]` (supports one level of nesting for dropdowns).

analytics are opt-in and only render in production builds (`hugo server` stays
quiet). `[params.analytics.neatstats] enable = true` adds the neatstats
`view.js` script. `[services.googleAnalytics] ID = "G-..."` adds hugo's built-in
gtag snippet, which honors `[privacy.googleAnalytics]`. leave either out and
nothing is added to the page.

### social links

`[[params.social]]` is an **ordered array of tables** — icons render on the home
page profile left-to-right in the order the entries appear. each entry is a
`service` plus a `value` (`rss` takes no value; it uses the site's rss output):

```toml
[[params.social]]
  service = "github"
  value = "sulrich"

[[params.social]]
  service = "mastodon"
  value = "https://social.lol/@sulrich"   # full url — mastodon is federated

[[params.social]]
  service = "rss"
```

supported services and the url each `value` builds:

| service                | value is…                    | url |
| ---------------------- | ---------------------------- | --- |
| `github`               | username                     | `https://github.com/<value>` |
| `mastodon`             | full profile url             | `<value>` |
| `linkedin`             | vanity name                  | `https://www.linkedin.com/in/<value>` |
| `email`                | address                      | `mailto:<value>` |
| `rss`                  | *(none)*                     | site rss feed |
| `strava`               | athlete id                   | `https://www.strava.com/athletes/<value>` |
| `bluesky` (`bsky`)     | handle                       | `https://bsky.app/profile/<value>` |
| `discogs`              | username                     | `https://www.discogs.com/user/<value>` |
| `threads` (`threads.net`) | username                  | `https://www.threads.net/@<value>` |
| `instagram`            | username                     | `https://www.instagram.com/<value>` |
| `youtube`              | channel handle               | `https://www.youtube.com/@<value>` |
| `lastfm` (`last.fm`)   | username                     | `https://www.last.fm/user/<value>` |
| `signal`               | username                     | `https://signal.me/#u/<value>` |
| `flickr`               | username                     | `https://www.flickr.com/photos/<value>` |

icons are font awesome brands, except `email`/`rss` (solid) and `discogs`, which
has no font awesome brand icon and borrows `fa-record-vinyl`. to add a service,
add a row to `$defs` in `layouts/_partials/social-links.html`: `url` is a
printf pattern (`%s` = the value) and `icon` is the font awesome class. an
unknown `service` logs a warning and is skipped.

every external entry (everything but `email` and `rss`) is also emitted as a
`<link rel="me">` in the `<head>` of every page, and the home profile icons carry
`rel="me"` too. that's what mastodon profile verification and indieauth look
for, whichever page of the site you point them at.
