# Architektura

Aplikace je statický SPA frontend bez backendu a databáze.

- `src/main.ts` — UI, navigace, vyhledávání a stav aplikace
- `src/style.css` — design system a responzivní layout
- `content/` — zdrojová Markdown dokumentace
- `scripts/generate-indexes.mjs` — build-time procházení obsahu a generování indexů
- `public/generated/` — generované JSON indexy
- `.github/workflows/pages.yml` — CI/CD GitHub Pages

Automatické procházení složek probíhá při buildu, nikoli za běhu v prohlížeči. To je nutné omezení statického hostingu.