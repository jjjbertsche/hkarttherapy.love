# hkarttherapy.love

This repo now powers the hkarttherapy.love marketing site using [Astro](https://astro.build/). The site is a single static page built with semantic HTML, scoped global styles, and a lightweight front-end script for the contact-form success state.

## Getting started

```bash
pnpm install
pnpm dev
```

Open the local dev server printed in your terminal (default `http://localhost:4321`).

## Available scripts

- `pnpm dev` – start Astro in development with hot module replacement.
- `pnpm build` – generate the production-ready static site in `dist/`.
- `pnpm preview` – preview the production build locally.
- `pnpm check` – type-check and validate the project via `astro check`.

## Deployment notes

- Static assets (fonts, images, resume PDF, CNAME) live in `public/` so they copy straight into the production build.
- The contact form posts to Web3Forms and redirects back with `?success=true`; the inline script handles the thank-you overlay.
- Update `astro.config.mjs` if the canonical site URL changes.
