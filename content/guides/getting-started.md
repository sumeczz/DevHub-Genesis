---
title: Začínáme s DevHub Genesis
category: Guides
tags: onboarding, documentation, workflow
favorite: true
updated: 2026-11-28
---
# Začínáme s DevHub Genesis

DevHub Genesis je statický vývojářský portál. Obsah spravujete jako Markdown soubory ve složce `content/`.

## Přidání dokumentu

1. Vytvořte soubor `.md` v odpovídající podsložce.
2. Přidejte metadata ve Front Matter.
3. Spusťte `npm run build`.
4. Dokument se automaticky objeví ve vyhledávání a knihovně.

## Front Matter

```yaml
---
title: Název dokumentu
category: Guides
tags: audit, architecture, ai
favorite: false
updated: 2026-11-28
---
```

## Funkce

- Knowledge Base a fulltextové vyhledávání
- AI Prompt Vault, Skills a PixelCraft centrum
- Oblíbené položky a historie v localStorage
- Dark / Light režim a responzivní navigace
- Mermaid diagramy a tisk / PDF export