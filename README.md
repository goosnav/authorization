# Goosnav authorization site

Public Google OAuth branding pages for Goosnav Comic Maker, hosted as Cloudflare Workers static assets.

- Application homepage — https://authorization.goosnav.shop/
- Privacy policy — https://authorization.goosnav.shop/privacy/
- Google authorized domain — `goosnav.shop`

Edit the HTML and CSS in `public/`. On Node.js 22 or newer, run `npm ci` and `npm run dev` to preview locally. Run `npx wrangler login` with an account that manages the goosnav.shop zone, then `npm run deploy` to publish or update the site. The custom domain is declared in `wrangler.jsonc`.

The desktop OAuth callback stays on localhost. This site requires no credentials, database or callback handler.
