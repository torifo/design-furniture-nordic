---
name: design-furniture-nordic
description: "furniture brand landing-page design study — 'nordic' theme/persona (pure HTML/CSS/JS, no build). Use when designing a 'nordic'-style furniture brand site aesthetic. The Art of Being Home. furniture brandの「nordic」テーマLPのデザイン参照スキル。"
---

# design-furniture-nordic

A landing-page **design study** for a fictional **nordic**-theme furniture brand (pure HTML + CSS + vanilla JS, no build, GitHub-Pages ready). Use this as a **style / design-system reference** when building a similar aesthetic.

架空の「nordic」テーマのfurniture brand LP デザイン研究。同種の世界観を作るときの**スタイル／デザインシステム参照**として使う。

## When to use / 使いどころ
- **EN:** designing a 'nordic'-style furniture brand site — match its palette, typography and layout discipline.
- **JP:** 「nordic」系のfurniture brandサイトを設計するとき。配色・タイポ・レイアウト規律を流用。

## Bundled assets / 同梱アセット
This skill folder is the reference implementation — start from these files:
- `index.html` — full page markup
- `style.css` — design tokens (CSS custom properties) + layout
- `script.js` — vanilla JS (if present)
- `README.md` — full bilingual doc, brand context and series links

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

### Overview
**furniture design research series** の「北欧」ペルソナ作品。

「Hvile」はノルウェー語で「安らぎ」を意味する。デザイン意識が高い住まい手（30〜45代）が求める「静けさと品格」を、Kinfolk誌的エディトリアル余白×スプリットヒーローで実現する。

---

### Brand
| | |
|--|--|
| **Brand** | HVILE |
| **Tagline** | The Art of Being Home. |
| **Aesthetic** | 北欧オーガニック × Kinfolk エディトリアル |
| **Target Persona** | 30–45代、素材と機能美を重視するデザイン志向の住まい手 |
| **Color** | Warm Linen `#F7F3ED` + Nordic Sage `#3A5537` + Warm Oak `#B5703A` |
| **Display Font** | Cormorant Garamond |
| **Body Font** | Outfit |

---

### Design Approach
アパレルデザイン研究（ARCH/LUEUR等）と同じ骨格パターンを持ちながら、色・フォント・テンポがペルソナによって別物になることを検証した最初の家具作品。

- **スプリットヒーロー**: 50/50 grid — 全面写真よりKinfolk的な静けさ
- **Cormorant Garamond weight 300**: 細さで品格を表現。重さでなく繊細さ
- **ウォームリネン背景**: 北欧の自然光・木材感。冷たい白を避けた
- **カスタムカーソル**: ウォームオーク `#B5703A` のドット
- **grain overlay**: `opacity: 0.025` でウッドテクスチャ的質感

---

## Tech / 技術
- Vanilla HTML / CSS / JS — single file (`index.html`)
- Google Fonts: [Cormorant Garamond](https://fonts.google.com/specimen/Cormorant+Garamond), [Outfit](https://fonts.google.com/specimen/Outfit)
- ビルドツール不要

## How to apply / 適用方法
1. Reuse `style.css` custom properties (color / type / spacing tokens) as the design-system base.
2. Copy `index.html` layout as the starting structure, then swap brand name and content.
3. Keep the palette, font pairing and layout discipline described above.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
