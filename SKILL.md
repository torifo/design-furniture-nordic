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
- `index.html` — the whole page in one file: markup, CSS (design tokens in `:root` at the top of `<style>`) and vanilla JS (end of `<body>`) / ページ全体。CSS の変数は `<style>` の先頭の `:root`、JS は末尾
- `spec.md` — design decisions, plus the button and layout rules / 設計の決定と、ボタンと配置の決まり
- `DESIGN_LEARNINGS.md` — why it looks this way, and what to carry over / この形にした理由と、次に効くこと
- `README.md` — brand context and series links / ブランドの背景とシリーズへのリンク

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
| **Text colors** | 本文 `#1A1712`、添え書き `#6F5F50`、暗い地は `#F7F3ED` と `#B5B2AC`。線の `#D8CEBC` と Warm Oak は文字に使わない |
| **Display Font** | Cormorant Garamond（300・400・300 italic） |
| **Body Font** | Outfit（400・500。日本語は端末のゴシック） |
| **Buttons** | 標準16px・小14px、高さ48px、太さ500、角丸0。塗りは最初の画面に1つだけ |
| **Section rhythm** | 上下の余白は 5rem（900px未満）／8rem（900px以上） |

---

### Design Approach
アパレルデザイン研究（ARCH/LUEUR等）と同じ骨格パターンを持ちながら、色・フォント・テンポがペルソナによって別物になることを検証した最初の家具作品。

- **スプリットヒーロー**: 50/50 grid — 全面写真よりKinfolk的な静けさ。スマホでは写真を3:2で上に置き、ソファを1台まるごと見せる
- **Cormorant Garamond weight 300**: 細さで品格を表現。重さでなく繊細さ
- **ウォームリネン背景**: 北欧の自然光・木材感。冷たい白を避けた
- **素材の帯**: 素材の名前の横に、その素材の色の小石。触れた所から順に跳ね、右端の石のボタンを押すと流れが休む
- **grain overlay**: `opacity: 0.025` でウッドテクスチャ的質感。動かさない

---

## Tech / 技術
- Vanilla HTML / CSS / JS — single file (`index.html`)
- Google Fonts: [Cormorant Garamond](https://fonts.google.com/specimen/Cormorant+Garamond), [Outfit](https://fonts.google.com/specimen/Outfit)
- ビルドツール不要

## How to apply / 適用方法
1. Reuse the custom properties in `:root` (top of the `<style>` in `index.html`: color / type / spacing tokens) as the design-system base.
2. Copy `index.html` layout as the starting structure, then swap brand name and content.
3. Keep the palette, font pairing and layout discipline described above.

## 流用するときの決まり / Rules when reusing
- **緑で塗るのは押せる所だけ / A green fill means pressable.** `#3A5537` の塗りは、主ボタン・開いたメニュー・石のボタンの3か所。ほかの操作は文字と細い線で見せ、触れると線が伸びる。 / Fill with sage only on the one primary button, the open menu and the stone button; every other action is text with a hairline that extends.
- **細い字は大きく、小さい字は濃く / Thin type big, small type dark.** Cormorant の 300 は 22px 以上で使う。添え書きは Outfit の 12px 以上で、明るい地は `#6F5F50`、暗い地は `#B5B2AC`。 / Cormorant 300 only at 22px and up; small text is Outfit at 12px or more in the muted text colors.
- **メニューは帯の下へ緑の面を下ろす / The menu drops as one green sheet.** 900px 未満だけ。細いセリフの大きな英語に、右端で小さな日本語を添える。 / Below 900px only: large light serif names with a small Japanese gloss on the right.
- **動きは素材の帯に1か所だけ / One signature motion, on the strip.** 小石は触れた所から外へ順に跳ねる。流れ続ける物には見える止めるボタンを付け、動きを減らす設定では止めて折り返す。押せない写真は触れても動かさない。 / Stones hop outward from the touch point. Anything that keeps moving ships with a visible stop button; pictures that are not links never react.
- **写真は木の色まで合わせる / Match the photo to the material named.** 「アッシュ」なら白っぽい木。灰と生成りの静かな部屋で、人の顔や他社の名前が写らないもの。 / Ash must look pale. Quiet grey-and-linen rooms, no faces, no brand names.
- **4枚の素材は行を割って組む / Interlock the four tiles.** 4/3 と 3/4 を `grid-template: 9fr 7fr 9fr / 1fr 1fr` でかみ合わせ、スマホでも2列のまま見せる。 / Split the rows so the tiles lock together with no holes, and keep two columns on phones.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
