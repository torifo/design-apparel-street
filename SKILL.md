---
name: design-apparel-street
description: "apparel / fashion brand landing-page design study — 'street' theme/persona (pure HTML/CSS/JS, no build). Use when designing a 'street'-style apparel / fashion brand site aesthetic. Wear What You Mean. apparel / fashion brandの「street」テーマLPのデザイン参照スキル。"
---

# design-apparel-street

A landing-page **design study** for a fictional **street**-theme apparel / fashion brand (pure HTML + CSS + vanilla JS, no build, GitHub-Pages ready). Use this as a **style / design-system reference** when building a similar aesthetic.

架空の「street」テーマのapparel / fashion brand LP デザイン研究。同種の世界観を作るときの**スタイル／デザインシステム参照**として使う。

## When to use / 使いどころ
- **EN:** designing a 'street'-style apparel / fashion brand site — match its palette, typography and layout discipline.
- **JP:** 「street」系のapparel / fashion brandサイトを設計するとき。配色・タイポ・レイアウト規律を流用。

## Bundled assets / 同梱アセット
This skill folder is the reference implementation — start from these files:
- `index.html` — the whole page in one file: markup, design tokens (`:root` custom properties in `<style>`) and vanilla JS (`<script>` at the end) / ページ全体。CSS の変数も JS もこの中
- `spec.md` — decisions and values (buttons, header, spacing, text colors) / 決めた値
- `DESIGN_LEARNINGS.md` — what to watch for next time / 次に作るときに効くこと
- `README.md` — full bilingual doc, brand context and series links

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

### Overview
| | |
|---|---|
| **Brand** | ARCH |
| **Persona** | street |
| **Live Site** | [design.apparel-street.riumu.net](https://design.apparel-street.riumu.net/) |
| **Custom Domain** | `design.apparel-street.riumu.net` |

### Design Concept
- **Color**: Off-black `#090907` × cyber lime `#C8FF00` × cream `#F4EFE6`. Secondary text is `--fg-muted` `#A39C92` on black and `--ink-muted` `#5E5852` on cream; `--line` `#6B6560` is for rules only
- **Typography**: Clash Display (display) × DM Sans (body), with Noto Sans JP for Japanese (900 in the big heading, never a synthesized bold)
- **Aesthetic**: Highsnobiety editorial × Shibuya streetwear
- **Buttons**: two type sizes (16px / 14px), one height (48px), one weight (700), square corners. One lime-filled primary per screen, black text on it
- **Header & menu**: 64px on phones, 72px from 761px up, logo on the left. On phones a menu button drops a lime `popover` like a shutter, with links in the same heavy type as the hero
- **Signature motion**: press the marquee and it stops while the letters topple to the right from where you pressed; press again and they stand up in reverse order and flow (modeled on "Domino Row" in UI Moments)
- **Photos**: garments that match each product name and color. Products in color; the hero and categories in black and white so that lime stays the only accent
- **UX**: Film grain overlay, parallax hero typography, asymmetric grid break, a marquee whose letters topple like dominoes when pressed

### 概要
| | |
|---|---|
| **ブランド** | ARCH |
| **ペルソナ** | street |
| **公開URL** | [design.apparel-street.riumu.net](https://design.apparel-street.riumu.net/) |
| **独自ドメイン** | `design.apparel-street.riumu.net` |

### デザインコンセプト
- **カラー**: オフブラック × サイバーライム × クリーム。補足の文字は、黒い地では `--fg-muted`、クリームの地では `--ink-muted`。`--line` は線だけ
- **フォント**: Clash Display（見出し）× DM Sans（本文）。日本語は Noto Sans JP（大きな見出しは 900。機械で太らせた字にしない）
- **世界観**: Highsnobiety × 渋谷エディトリアル
- **ボタン**: 文字は 16px と 14px の 2 つ、高さ 48px・太さ 700・角丸 0 は共通。蛍光の塗りに黒い文字の主ボタンは 1 画面に 1 つ
- **頭の帯とメニュー**: スマホ 64px・761px 以上 72px、ロゴは左。スマホは「メニュー」ボタンで、蛍光の `popover` がシャッターのように下り、ヒーローと同じ太い文字がせり上がる
- **その店らしい動き**: 流れる帯を押すと止まり、押した所から右へ文字が順に倒れる。もう一度押すと、逆の順に起きて流れる（手本は UI Moments の「Domino Row」）
- **写真**: 商品名と中身・色が合う服の写真。商品はカラー、ヒーローと分類は白黒にして、色は蛍光だけを目立たせる
- **UX**: フィルムグレイン、超大型パララックスタイポグラフィ、グリッドブレイク、押すと文字がドミノのように倒れる帯

## Tech / 技術
- Pure HTML + CSS Custom Properties + Vanilla JS
- Fontshare (Clash Display) + Google Fonts CDN
- No framework, no build step — GitHub Pages ready

## How to apply / 適用方法
1. Reuse the `:root` custom properties in `index.html` (color / type / spacing tokens) as the design-system base.
2. Copy `index.html` layout as the starting structure, then swap brand name, photos and content.
3. Keep the palette, font pairing and layout discipline described above.

## 流用するときの決まり / Rules when reusing
- **蛍光の色 / Lime**: 黒い地の上で、印と短い英字に使う。面で使うのは、主ボタン・商品の札・スマホのメニューだけ。クリームの地の上では読めないので使わない。 / On black, use lime for marks and short Latin labels; as a surface only for the primary button, product badges and the phone menu; never on cream, where it is unreadable.
- **並びの崩し / Grid break**: 上端をずらすのは上の段だけ。1 枚だけの段は大きくし、右端を上の段の線にそろえる。下の分類は整列させて対比を作る。 / Stagger only the top row; enlarge a lone card and align its right edge to a line above; keep the categories aligned for contrast.
- **最初の画面 / Hero**: 大文字は `vw` と `svh` の小さいほうで決め、360×740 で主ボタンまで入れる。人物の写真は、顔が帯に隠れず、真ん中で切れない位置にする。 / Size the headline by the smaller of `vw` and `svh` so the primary button fits at 360×740, and position the photo so the face is neither hidden by the header nor cropped out.
- **流れる帯 / Marquee**: 止めるボタンを必ず付け、1 セットの幅を画面幅以上にする。倒れる動きはこの帯だけに使う。 / Always ship a stop button, make one set at least as wide as the viewport, and use the domino motion nowhere else.
- **中を抜いた文字 / Outlined text**: `color` は線の色、中は `-webkit-text-fill-color`、`paint-order: stroke fill`。塗りを透明にすると、日本語は字画の重なりが見える。 / Set `color` to the stroke color, fill with `-webkit-text-fill-color` and use `paint-order: stroke fill`; a transparent fill exposes overlapping strokes in Japanese.
- **やってはいけないこと / Don't**: 自作のカーソル、入りの画面で写真や字体を待つこと、商品名と合わない見本写真。 / No custom cursor, no intro that waits for photos or fonts, no placeholder photos that do not show the named garment.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
