# everygraph.org

The website of [Everygraph](https://github.com/everygraph-org/everygraph): one page and a
404 page, as static files. There is no build step and no JavaScript.

| Path | What it is |
|---|---|
| `index.html` | The page. |
| `404.html` | The page for an address that does not exist. |
| `assets/site.css` | The one stylesheet, light and dark theme. |
| `assets/fonts/` | Inter and JetBrains Mono, subset to Latin, with their licences (SIL Open Font License 1.1). |
| `assets/social.png` | The image that links on other sites show (Open Graph). |
| `assets/avatar.png` | The mark as a square picture, for the project's profiles (GitHub, registries); the Seal of the Everygraph style without its round corners. |
| `favicon.svg`, `favicon.ico`, `apple-touch-icon.png` | The Everygraph mark. |
| `robots.txt`, `vercel.json` | Crawler rules; clean URLs and security headers. |

The colours, type and marks come from the Everygraph style: `design/system/` and
`design/preview/style/SPEC.md` in the main repository. Change a value there first, then
here.

The site sets no cookies, has no analytics and loads nothing from other sites. The
Content-Security-Policy in `vercel.json` (`default-src 'self'`) enforces the last point.

## Preview

```sh
python3 -m http.server --bind 127.0.0.1 8000
```

Then open <http://127.0.0.1:8000/>. The local server does not send the headers of
`vercel.json`.

## Deploy

Vercel serves this repository as is: no framework, no build command, the root directory
as the output. Once the repository is connected to the Vercel project of
<https://everygraph.org>, a push to `main` deploys the production site.

## Licence

Apache-2.0 ([LICENSE-APACHE](LICENSE-APACHE)) or MIT ([LICENSE-MIT](LICENSE-MIT)), at
your option, as the Everygraph project. The fonts keep their own licence
(`assets/fonts/`).
