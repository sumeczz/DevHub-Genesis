---
title: PixelCraft — Architecture Overview
category: PixelCraft
tags: pixelcraft, architecture, game-dev
favorite: false
updated: 2026-11-28
---
# PixelCraft — Architecture Overview

## Cíle architektury
PixelCraft má být modulární nástrojový řetězec pro tvorbu herních světů, postav a assetů.

## Hlavní moduly
- **AI Engine** — orchestrace generování a správa promptů
- **World Editor** — editace herního světa
- **Character Generator** — tvorba a export postav
- **Asset Pipeline** — validace, optimalizace a balení assetů
- **Export System** — výstupní formáty a integrace s enginy

## Vazby modulů
```mermaid
flowchart TD
 A[PixelCraft Workspace] --> B[AI Engine]
 A --> C[World Editor]
 A --> D[Character Generator]
 B --> E[Asset Pipeline]
 C --> E
 D --> E
 E --> F[Export System]
```