# wolfmuschio.dev

Source for [wolfmuschio.dev](https://wolfmuschio.dev): plain HTML and CSS, no build step, no
JavaScript, no web fonts, no trackers.

- `index.html`: the home page. `404.html`: GitHub Pages' not-found page.
- `style.css`: the one stylesheet; light and dark follow the system setting.
- `img/`: the header avatar, the project screenshot and the social sharing card.
- `favicon.ico`, `apple-touch-icon.png`: the browser-tab and home-screen icons.
- `CNAME`: the custom domain for GitHub Pages. `.nojekyll`: serve files as they are.

GitHub Pages publishes the whole repository, this file included, so nothing private belongs
here. `.gitignore` keeps notes, drafts and tool folders out by default.

Each page carries a content security policy in a `<meta>` tag that allows only this site's own
images and stylesheet: no scripts, no frames, nothing from other sites. A new kind of resource
needs the policy changed on both pages. Outbound links send no referrer.

To preview, open `index.html` in a browser, or serve the folder with any static file server so
the root-relative links (`/style.css`) resolve.

© 2026 Wolf Muschio. All rights reserved.
