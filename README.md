# graphverse.com

The Graphverse product site: one static page (`index.html`, hash-routed sections), served by GitHub Pages.

- `index.html` — the whole site, CSS and script inline
- `favicon.svg` — the logo mark
- `CNAME` — the custom domain for GitHub Pages

Preview locally by opening `index.html` in a browser.

## Publishing

GitHub Pages, from `main`, root folder. DNS for `graphverse.com` (at the registrar's DNS):

- `A @` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
- `CNAME www` → `atomgraph.github.io`

## Not live yet

- The contact form is not connected to a mailbox: it shows a notice and sends nothing.
- The Get started page links `https://graphverse.com/compose.yaml`, which does not exist until the self-install ships.
