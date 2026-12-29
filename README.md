# RK Group of Company, corporate website

Astro static site, 13 pages, blue and orange. Real photographs, no 3D and no animation.

    npm install
    npm run dev                                   # http://localhost:4321
    SITE_URL=https://your-domain npm run build    # output in dist/

`SITE_URL` adds canonical links, the sitemap and full social-share image links. Set it before going live.
On Windows PowerShell: `$env:SITE_URL="https://your-domain"; npm run build`

## Deploy

- **Cloudflare Pages** (recommended): connect the GitHub repo, framework preset **Astro** (or None), build command `npm run build`, output directory `dist`, and add environment variables `SITE_URL=https://your-domain` and `NODE_VERSION=22.24.0` (also pinned in `.node-version`).
- **Cloudflare Workers Static Assets**: `wrangler.jsonc` is included — run `SITE_URL=https://your-domain npm run build && npx wrangler deploy`.
- **Vercel**: import the folder, framework preset Astro, add `SITE_URL` as an environment variable.
- **Hostinger or any other host**: upload the contents of `dist/` to `public_html`.

## Edit

| What | Where |
| --- | --- |
| Phones, email, address, WhatsApp number | `src/data/site.ts` |
| Services, scope of work, clients, leadership text | `src/data/site.ts` |
| Photographs | `src/assets/photos/` (keep the file name, replace the picture) |
| Colours and shared styles | `src/styles/global.css` |

Set `whatsapp: ''` in `site.ts` to remove the WhatsApp button.
When real project photos go in, remove "Photographs are illustrative." from `src/components/Footer.astro`.
