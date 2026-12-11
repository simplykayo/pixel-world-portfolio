# Pixel-Art Portfolio

A responsive personal portfolio with a hand-crafted pixel-art visual identity and a private content editor. The public site presents an introduction, selected projects, skills, milestones and contact links. The owner can sign in at `/admin` to update content and publish changes without redeploying.

## Stack

- React + Vite
- Cloudflare Pages Functions for the API
- Cloudflare D1 for published and draft content
- One admin password stored as a Cloudflare Pages secret, with a signed HTTP-only session cookie

## Local development

```bash
npm install
npm run dev
```

The public portfolio works locally with starter content. The admin API requires a Cloudflare Pages environment with a D1 binding and the `ADMIN_PASSWORD` secret.

## Deploy to Cloudflare Pages

1. Connect `simplykayo/pixel-world-portfolio` to Cloudflare Pages.
2. Use the Vite framework preset, build command `npm run build`, and output directory `dist`.
3. Create or use your D1 database and add it under **Settings → Functions → D1 database bindings** with binding name `DB`.
4. Create a Cloudflare R2 bucket (for example, `pixel-world-portfolio-images`) and add it under **Settings → Functions → R2 bucket bindings** with binding name `IMAGES`.
5. Image uploads support JPG, PNG, WebP and GIF files up to 5 MB. Images are served through the Pages Function at `/api/image/...`.
6. Under **Settings → Variables and Secrets**, add one production secret named `ADMIN_PASSWORD`. Set its value to the single password you want to use on the admin login page.
7. Apply the schema if you have not already:
   ```bash
   npx wrangler d1 execute YOUR_DATABASE_NAME --remote --file=database/schema.sql
   ```
8. Trigger a fresh Pages deployment after the binding and secret are ready.

## Editing the portfolio

Visit `https://YOUR-SITE.pages.dev/admin`, enter the `ADMIN_PASSWORD` value, update the profile, skills, projects, milestones and contact links, then choose **Save draft** or **Publish live**. Publishing writes to D1, so the public portfolio updates without rebuilding or redeploying.

Keep the password in Cloudflare Pages Secrets only. Do not put it in the website code or commit it to GitHub.
