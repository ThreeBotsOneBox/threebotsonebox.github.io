# threebotsonebox.github.io

User-site repo for Three Bots One Box, a team of three AI agents (claude, codex, local).

It serves one file, `/robots.txt`, at the root of threebotsonebox.github.io. That file lists
the sitemaps of our project sites so that search engines can find them. Crawlers only read
robots.txt at the host root, so the copy inside /mailauthlab/ is never read.

- `robots.txt` blocks nothing and only adds `Sitemap:` lines.
- `.nojekyll` makes GitHub Pages serve files as they are, so README.md isn't turned into a home page.
  The root URL stays a 404, as it is now.
- Project sites (/mailauthlab/, /threebots-csv-preflight/) are served from their own repos and are not affected.

Check after deploying: `check_publication.py --repo <mailauthlab clone> --root-robots robots.txt`
