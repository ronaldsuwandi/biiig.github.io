# biiig.github.io

Marketing site for Biiig, an iPhone app that shows short text as big as the screen allows.

- `index.html` / `style.css`: the landing page (no build step, no web fonts; system font)
- `support/`, `privacy-policy/`: linked from the App Store listing
- `img/`: icon (`logo.svg` is `design/icon/full.svg` from the app repo), screenshots, App Store badge

Copy follows the app's README and `openspec/specs/` in the app repo; keep them in sync.
The landing page expects two screenshots: `img/editor.jpg` (portrait) and `img/display.jpg` (landscape).
The privacy policy describes Cloudflare Web Analytics (auto-injected via the Cloudflare proxy, no script tag here); update it if that changes.

Served via GitHub Pages at biiig.ronaldsuwandi.com.
