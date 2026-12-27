# lmarqs.github.io

The source of [lmarqs.github.io](https://lmarqs.github.io/): one page with a short introduction and a list of open
source projects. GitHub Pages publishes the `master` branch.

- `index.html` holds the whole page. To add a project, copy an `<li>` in the matching list.
- `robots.txt` lists the sitemap of each project site, because crawlers read it only at the root of the host. A new
  project site adds its line there.
- `assets/` holds the favicon, and the Familjen Grotesk font and its license.
- The `WebSite` data and the favicon in `index.html` set the name and icon Google shows for every project site on this
  host, because it reads them only at the root. The favicon has to be a file: Google does not crawl a `data:` URL.

To preview it, open `index.html` in a browser.
