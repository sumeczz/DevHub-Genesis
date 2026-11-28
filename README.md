# DevHub Genesis

Osobní statický vývojářský portál, znalostní báze, AI Prompt Vault a PixelCraft centrum.

## Požadavky
- Node.js 20+
- npm

## Lokální spuštění
```bash
npm install
npm run dev
```

## Produkční build
```bash
npm run build
npm run preview
```

Build automaticky projde `content/` a vytvoří JSON indexy v `public/generated/`. Není potřeba ručně udržovat manifest.

## Obsah
Markdown soubory ukládejte do `content/skills/`, `prompts/`, `projects/`, `research/`, `tools/`, `workflows/`, `guides/`, `checklists/`, `pixelcraft/`, `architecture/` nebo `vault/`.

## Technická poznámka
Prohlížeč na GitHub Pages nemůže libovolně procházet adresáře serveru. Proto indexace probíhá při buildu; aplikace zůstává čistě statická bez backendu a databáze.

## Funkce
- Lunr fulltextové vyhledávání
- Markdown, syntax highlighting, Mermaid
- Oblíbené a historie v localStorage
- Dark / Light režim
- Responzivní navigace
- Tisk / PDF export přes dialog prohlížeče

Licence: MIT — upravte podle potřeby.