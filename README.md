# HVILE — design-furniture-nordic

> **架空ブランド注記**: HVILEは本デザイン研究のために作成した架空ブランドです。実在のブランド・店舗・商品ではありません。

---

## Overview

**furniture design research series** の「北欧」ペルソナ作品。

「Hvile」はノルウェー語で「安らぎ」を意味する。デザイン意識が高い住まい手（30〜45代）が求める「静けさと品格」を、Kinfolk誌的エディトリアル余白×スプリットヒーローで実現する。

---

## Brand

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

## Design Approach

アパレルデザイン研究（ARCH/LUEUR等）と同じ骨格パターンを持ちながら、色・フォント・テンポがペルソナによって別物になることを検証した最初の家具作品。

- **スプリットヒーロー**: 50/50 grid — 全面写真よりKinfolk的な静けさ。スマホでは写真を3:2で上に置き、ソファを1台まるごと見せる
- **Cormorant Garamond weight 300**: 細さで品格を表現。重さでなく繊細さ
- **ウォームリネン背景**: 北欧の自然光・木材感。冷たい白を避けた
- **素材の帯**: 素材の名前の横に、その素材の色の小石。触れた所から順に跳ね、右端の石のボタンを押すと流れが休む
- **grain overlay**: `opacity: 0.025` でウッドテクスチャ的質感。動かさない

---

## Tech

- Vanilla HTML / CSS / JS — single file (`index.html`)
- Google Fonts: [Cormorant Garamond](https://fonts.google.com/specimen/Cormorant+Garamond), [Outfit](https://fonts.google.com/specimen/Outfit)
- ビルドツール不要

## Local Development

```bash
open index.html
# または
python3 -m http.server 8080
```

---

## Install as a skill / スキルとして導入

This repo ships a cross-agent **`SKILL.md`** (open standard) usable by both Claude Code and Codex CLI as a design-reference skill. Link the repo into the agent's skills directory:

このリポジトリは Claude Code / Codex CLI 共通の **`SKILL.md`**（オープン標準）を同梱し、デザイン参照スキルとして使えます。

```bash
# Claude Code
ln -s "$(pwd)" ~/.claude/skills/design-furniture-nordic
# Codex CLI
ln -s "$(pwd)" ~/.codex/skills/design-furniture-nordic
```

Restart the agent; it is matched automatically by the skill's `description` (skill name: `design-furniture-nordic`). / エージェント再起動後、`description` に基づき自動マッチします。

## Series

このリポジトリは **furniture design research series** の一作です。

| Theme | Brand | Aesthetic | Persona | Site |
|-------|-------|-----------|---------|------|
| **nordic** | **HVILE** | **北欧オーガニック** | **30–45代、素材重視の住まい手** | [design.furniture-nordic.riumu.net](https://design.furniture-nordic.riumu.net/) |
| luxury | VELA | ラグジュアリー・アトリエ | 40–60代、ラグジュアリー層 | [design.furniture-luxury.riumu.net](https://design.furniture-luxury.riumu.net/) |
| artisan | BURL | 職人工房・カタログ | 25–45代、クラフト志向 | [design.furniture-artisan.riumu.net](https://design.furniture-artisan.riumu.net/) |
| urban | BLOC | アーバン・グラフィック | 20–35代、都市生活者 | [design.furniture-urban.riumu.net](https://design.furniture-urban.riumu.net/) |

## ライセンス

© 2026 torifo. All rights reserved.

無断での利用・改変・再配布はできません。

同梱の `SKILL.md` を手元のエージェントに読ませて、デザインの参考にすることはできます。

写真は Unsplash のもので、[Unsplash License](https://unsplash.com/license) に従います。
