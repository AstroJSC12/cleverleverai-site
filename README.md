# CleverLeverAI Landing Page

Static single-page marketing site for [CleverLeverAI](https://cleverleverai.com) — zero-code Grok Bot setup and coaching for small business owners and busy operators.

## Structure

- `index.html` — Single-page markup, inline SVG brand mark, theme-aware Calendly embed, and minimal JS (light/dark toggle + mobile nav)
- `styles.css` — Responsive warm editorial light mode (default) and deep navy & brushed gold dark mode via CSS variables
- `favicon.svg` — Minimalist geometric lever + orb SVG favicon
- `wrangler.jsonc` — Cloudflare Workers static assets config, including pull request previews
- `.assetsignore` — Keeps repo files such as `.git` and `README.md` out of the public Worker upload

No build step, bundler, or package dependencies required.

## Local Preview

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Deploy on Cloudflare Pages (Zero-Config)

1. Go to **Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git**.
2. Select the `AstroJSC12/cleverleverai-site` repository.
3. Configure build settings:
   - **Production branch:** `main`
   - **Framework preset:** `None`
   - **Build command:** *(leave blank)*
   - **Build output directory:** `/` *(or leave blank)*
4. Click **Save and Deploy**.
5. Under **Custom domains**, add `cleverleverai.com` (and optionally `www.cleverleverai.com`).

Every push to `main` automatically deploys to Cloudflare Pages.

## Cloudflare Workers Builds

If the site is connected as a Worker instead of a Pages project, Workers Builds uses `wrangler.jsonc`. Leave the build command blank, keep the deploy command as `npx wrangler deploy`, and use `npx wrangler preview` for pull request previews.
