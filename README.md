# Arts for Impact (Astro)

His page, split into one Astro component per section, plus an optional "artsy" layer.

- `src/styles/base.css` is his original global CSS. Each section's own CSS sits in its component as `<style is:global>`, unchanged.
- `src/styles/artsy.css` is the restyle layer. Delete its import in `src/layouts/Layout.astro` to see the original look.
- `_reference/index.original.html` is his page, for side-by-side checks.
- Photos and logo are in `public/team` and `public/brand`. Replace them with the originals from him.
- Form: paste a Formspree URL into `ENDPOINT` in `src/components/SiteScript.astro`. Empty means preview mode.

## Run
```
npm install
npm run dev      # http://localhost:4321
npm run build    # outputs dist/
```

## Deploy
Netlify: build `npm run build`, publish `dist`. GitHub Pages: set `site` and `base` in `astro.config.mjs`.

## Suggested commits
```
git init -b main
git add package.json astro.config.mjs tsconfig.json .gitignore README.md public _reference
git commit -m "init astro project with assets"
git checkout -b dev
git add src/styles/base.css src/layouts src/components/Sprite.astro src/components/SiteScript.astro src/components/Nav.astro src/components/Footer.astro src/pages
git commit -m "layout, base css, nav, footer"
git add src/components/Hero.astro src/components/Now.astro src/components/About.astro src/components/Team.astro src/components/Why.astro
git commit -m "top sections"
git add src/components/Programmes.astro src/components/Initiatives.astro src/components/Muses.astro
git commit -m "programmes, initiatives, facts and muses"
git add src/components/Impact.astro src/components/Partner.astro src/components/GetInvolved.astro
git commit -m "impact, partner, get involved"
git add src/styles/artsy.css && git commit -m "artsy restyle layer"
git remote add origin git@github.com:YOUR-USER/arts-for-impact.git
git push -u origin main dev
```
