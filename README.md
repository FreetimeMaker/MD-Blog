# MD-Blog

A static Markdown blog hosted on **GitHub Pages**, at **https://blog.free-time.me**. No Node API, serverless functions, or secrets are required in production. Node.js 24 is only needed for builds and local previews.

## Architecture

- The build renders `public/md/index.md` with Marked into the homepage.
- The build reads Markdown recursively from public/blogs and generates title-based routes, filename aliases, and a static JSON file.
- The browser loads the static JSON file from the same site. No external blog API is used.
- Blog Markdown uses Marked and DOMPurify (bundled locally, not a CDN). HTML formatting is supported; executable HTML, event handlers, and unsafe links are removed. Post titles, categories, slugs and error messages are rendered through DOM/text APIs, never HTML interpolation.
- The existing stylesheet, theme toggle with local storage, category AND filtering (case-insensitive), and localized Discord timestamps (`t`, `T`, `d`, `D`, `f`, `F`, `R`) are retained. Relative timestamps refresh every 30 seconds.
- Category titles use `A`, `A & B`, or `A, B & C`.

## Local development

```sh
npm ci
npm run dev
```

Open `http://localhost:3000`. `npm start` does the same. `PORT` changes the preview port. The preview serves only `dist` and mimics Pages' 404 fallback. Stop and rerun after changing source files (no watcher).

```sh
npm run build
npm test
```

Build output is in ignored `dist/`. Local filenames provide legacy slugs, the first H1 provides the title (falling back to the filename), and a `Categories:` line supplies comma-separated categories. Duplicate local filename slugs or invalid local routes fail the build before replacing the previous artifact.

Tests require a completed build and exercise rendering with mocked local data, Markdown discovery, metadata/Markdown security, canonicals, every generated post directory, and the preview server. Builds and tests do not require an external API.

## Routes and existing links

| URL | Behaviour |
| --- | --- |
| `/` | Pre-rendered homepage (also readable without JavaScript) |
| `/blog` or `/blog/` | Blog list; Pages may redirect to the trailing slash |
| `/blog/?category=Apps,Android` | Intersection of categories |
| `/blog/<encoded-slug>/` | Title-based post links; HTTP 200 when built |
| `/blog/<encoded-slug>` | Same post; Pages may redirect to the trailing slash |
| `/blog/?post=<encoded-slug>` | Compatible old query link, HTTP 200; clean canonical |
| `/api/blog/<slug>` | Existing link rendered by `404.html` |
| `/api/blog.js` | Legacy list alias via `404.html` |

Generated links and canonicals use title-based paths: **XMRiGUI Update V2.0.0** becomes **https://blog.free-time.me/blog/xmrigui-update-v2-0-0/**, resolved to filename slug `xmrigui`. Build and browser share `public/scripts/post-routes.js`: NFKD normalization, removal of combining marks, lowercase ASCII, non-alphanumeric runs replaced by a hyphen, and trimmed edge hyphens. Missing, empty or overlong title slugs fail validation. Duplicate title paths and title/filename-alias collisions fail explicitly, independent of list order; fix the conflicting Markdown metadata before rebuilding. Filename slugs are validated as portable directory names. The trailing slash matches the actual directory index on Pages and avoids its directory redirect. Query and legacy API URLs remain readable; successful runtime rendering sets their canonical to the clean post URL and uses `history.replaceState` to normalize the address bar when the validated post list is available (preserving unrelated query parameters and fragments).

Renaming a title changes its canonical path. Filename-based links remain compatible as long as the filename stays the same.

The fallback renders directly at the original URL and preserves query strings. New posts require a build and deployment. `/api/blog/<slug>` aliases also retain HTTP 404. GitHub Pages cannot rewrite arbitrary paths with HTTP 200; crawlers and link checkers can treat fallback links as missing. Unknown paths display “Page not found” rather than the list. Post content, dynamic titles and social previews are not server-rendered: the generated files are shells with canonical metadata, not server-rendered Markdown.

The Back link is intentionally absolute: **https://blog.free-time.me/blog** inside posts, **https://blog.free-time.me** otherwise, including in local previews. The brand links to `/`.

## Deployment to GitHub Pages

`.github/workflows/pages.yml` builds and tests on pushes to `main` and on manual dispatch, uploads only `dist`, and deploys using the official Pages actions with scoped deployment permissions. Push changes to the Markdown files to publish them with the next deployment.

1. In repository **Settings → Pages → Build and deployment**, select **GitHub Actions**.
2. Configure the custom domain **blog.free-time.me** in Pages settings. This domain was already used by the existing navigation; the build writes it into `dist/CNAME` as well. The repository also retains its root `CNAME` file.
3. Configure a DNS CNAME for `blog.free-time.me` pointing to `freetimemaker.github.io` (not a repository path). Remove conflicting DNS records/old Vercel targeting for this host. Verify domain ownership in GitHub if requested.
4. Run the workflow, wait for DNS and certificate provisioning, then enable **Enforce HTTPS** in Pages settings.
5. Verify `/`, `/blog/`, `/blog/xmrigui-update-v2-0-0/` (HTTP 200 and canonical), an old query post URL, and an old `/api/blog/<slug>` fallback link on the live domain.

The configuration deliberately targets the custom domain root, with root-relative assets. A project URL such as `freetimemaker.github.io/MD-Blog/` without that domain is **not supported** without base-path changes. No automatic DNS changes are made by this repository. The old Vercel configuration and Node handlers have been removed.

## Editing content

- Edit `public/md/index.md` for the homepage; its first H1 is the title. As before, top-level H1 lines are removed from the body.
- Add or edit Markdown files under public/blogs (including subdirectories), then rebuild and deploy. The first H1 sets the title and a comma-separated Categories: line sets the tags.
- Edit `public/styles/style.css` for the design, `public/views/home.html` for the shared shell, and `public/scripts/` for browser behaviour. The homepage Markdown is trusted repository content, rendered at build time; Blog Markdown is sanitized at runtime.

## License

Created by [Freetime Maker](https://github.com/FreetimeMaker). GPL-3.0-only; see [LICENSE.txt](LICENSE.txt). Marked and DOMPurify retain their upstream licenses in npm dependencies.
