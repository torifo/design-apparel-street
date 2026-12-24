# ARCH — design-apparel-street Spec

**Status:** Approved  
**Author:** torifo  
**Created:** 2026-05-18  
**Updated:** 2026-12-24

---

## 1. Overview

### Problem Statement
ストリートウェア好きの若者（19–24歳）が好むブランドサイトは「重い・遅い・情報過多」か、反対に「地味すぎてカルチャーを感じない」かに二極化しており、エディトリアル誌のような没入感とストリートの生々しさを両立するデザインは希少。

### Goal
Highsnobiety的エディトリアル感と渋谷ストリートの緊張感を体現した架空ブランド「ARCH」のランディングページを実装し、デザイン研究として公開する。フィルムグレイン・グリッドブレイク・押すと文字が倒れる帯などのUIテクニックを検証する。

### Non-Goals
- 実際のカート・決済機能
- CMS・データベース連携
- ユーザー認証

### Background
- ARCHは本デザイン研究のために作成した架空ブランドであり、実在のブランド・店舗・商品ではない
- `design-apparel-street` リポジトリ、`design.apparel-street.riumu.net` 独自ドメイン予定
- 同シリーズ4作のうちの1作

---

## 2. User Stories

| ID | Persona | Want to | So that |
|----|---------|---------|---------|
| US-01 | street（19–24歳・男性中心） | ページを開いた瞬間にブランドのクールさを感じたい | 「自分のためのブランド」と即座に判断できる |
| US-02 | street | 商品を雑誌を見るように流し見したい | 気になったものをピックできる |
| US-03 | street | ブランドのスタンスを短い言葉で確認したい | 哲学が合うかを判断できる |
| US-04 | street | スマートフォンでも同じ体験を得たい | 外出先でも余韻を持てる |

### Acceptance Criteria (EARS notation)

**US-01: ファーストビューでのブランド体験**
- WHEN ページを開いた THEN ローダー（ロゴ+バー）が、写真や字体の読み込みを待たずに1秒で消え、ヒーローが現れる
- WHEN ヒーローが表示された THEN 超大型タイポグラフィ「WEAR WHAT YOU MEAN.」がサイバーライムのアクセントとともに視認できる
- WHEN ユーザーがスクロールし始めた THEN ヒーローのタイポグラフィがパララックスで浮き上がる

**US-02: 商品グリッドブラウズ**
- WHEN ユーザーが商品グリッドに到達した THEN 4枚の商品が非対称オフセット配置で表示される
- WHEN 商品カードにホバーした THEN 画像がズーム（scale 1.07）+ グレースケール解除される
- WHEN スクロールで商品が視野に入った THEN staggeredフェードインが実行される
- WHEN 分類（TOPS / BOTTOMS）を押した THEN 新着の合う商品へ移り、写真に蛍光の枠が一度だけ出る

**US-03: ブランドスタンス確認**
- WHEN ストーリーセクションに到達した THEN 白背景反転セクションでブランドステートメントが読める
- WHEN ユーザーが読んだ THEN 「服は言語だ」のコンセプトと2段組テキストが確認できる

**US-04: モバイル対応**
- WHEN 360px幅で閲覧した THEN 全セクションが横スクロールなしで表示され、文字が切れない
- WHEN 360×740の画面で開いた THEN 主ボタンまでが最初の画面に入る
- WHEN 「メニュー」を押した THEN 蛍光の面が下りて行き先が出て、選ぶと閉じて対象の節へ移る

---

## 3. Functional Requirements

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-01 | ページロードアニメーション（ARCH ロゴ+バー） | P0 | CSSだけで動き、1秒で消える。動きを減らす設定では出さない |
| FR-02 | フィルムグレイン固定オーバーレイ | P0 | SVG noise, opacity 0.04 |
| FR-03 | カーソルは標準のまま | P0 | 自作の丸いカーソルは使わない |
| FR-04 | フルスクリーンヒーロー（写真+超大型タイポ+CTA） | P0 | パララックス付き |
| FR-05 | 12カラムグリッドブレイク商品配置（4商品） | P0 | 非対称オフセット。4枚目は大きく見せる |
| FR-06 | マーキーテキスト（無限ループ） | P1 | 押すと止まり、文字が順に倒れる。もう一度押すと起きて流れる |
| FR-07 | ブランドストーリー（ライト背景反転） | P1 | アウトラインテキスト |
| FR-08 | カテゴリセクション（2カラム大判） | P1 | 白黒の写真。押すと新着の合う商品へ移る |
| FR-09 | フィーチャーストリップ（3カラム） | P2 | 送料・返品・サステナ |
| FR-10 | スクロールリビールアニメーション | P1 | IntersectionObserver。JSが動いたときだけ隠す |
| FR-11 | ナビ（スクロールでブラー+ボーダー） | P0 | 760px以下は「メニュー」ボタンで開く |
| FR-12 | モバイルファースト対応（360px基準） | P0 | |

---

## 4. Architecture

### Page Structure

```
index.html
├── <div class="loader">           # ARCH ロゴ + プログレスバー
├── <div class="grain">            # fixed, pointer-events:none
├── <header>                       # ロゴ左、リンク右（スマホはボタンで開くメニュー）
├── <section class="hero">         # フルスクリーン + パララックス
├── <section id="arrivals">        # 12カラムグリッドブレイク
├── <div class="marquee">          # 無限スクロール + 止めるボタン
├── <section class="story">        # 白背景反転
├── <section>                      # 分類（2カラム）
├── <section class="features">     # 3カラムストリップ
└── <footer>                       # ミニマル
```

### Component Responsibilities

| Component | Responsibility |
|-----------|---------------|
| Loader | ブランドロゴのファーストインプレッション演出 |
| Grain | フィルム質感。全体に固定オーバーレイ |
| Hero | 超大型タイポで世界観を一撃で伝える |
| Arrivals | 非対称グリッドで「雑誌を見ている」感 |
| Marquee | ブランドキーワードとエネルギーの供給。押すと止まり、文字がドミノのように倒れる |
| Story | 白地反転でセクション間のメリハリ |

### Key Design Decisions

| Decision | Chosen | Rationale | Rejected alternatives |
|----------|--------|-----------|----------------------|
| テーマ | ダークモード（オフブラック） | ストリートウェアの重力感・シリアスさ | ライト（trendと被る） |
| Display font | Clash Display（Fontshare） | 幾何学コンデンスでハイプカルチャー感 | Anton（汎用すぎ）、Impact（古い） |
| アクセントカラー | サイバーライム #C8FF00 | 黒背景との最大コントラスト、Y2K感 | 赤（ありきたり）、白（地味） |
| グリッド | 12カラムブレイク（非対称）。4枚目は6カラムで、右端を2枚目とそろえる | 雑誌的発見感。整列は単調。1枚だけの段は大きく見せると、右の空きが抜けに見えない | 等幅4カラム（FORMっぽい） |
| カーソル | 標準 | リンクや文字の上で形が変わり、触る画面でも邪魔にならない | ドット+遅延追従リング（左上に残り、操作の手がかりにもならない） |
| 店らしい動き | 流れる帯の文字が、押した所から右へ順に倒れ、逆の順に起きる | 「止める／流す」と「倒れる／起きる」の意味が合い、指・マウス・キーのどれでも同じに動く | 分類や新着のカードを倒す（押すと移動するリンクなので、倒れた姿が残らない） |
| 写真 | 商品名と中身・色が合うものだけ。新着はカラー、ヒーローと分類は白黒 | 色は商品と蛍光だけに任せる | 番号で引く見本写真（海や山が出て、商品名と合わない） |
| Grain強度 | opacity 0.04 | 主張しすぎず質感を出す | 0.08（うるさい）、0（質感なし） |

---

## 5. Design System

### Color Palette
```css
--bg:           #090907;   /* オフブラック */
--bg-sub:       #111110;
--bg-card:      #131310;
--fg:           #F4EFE6;   /* クリームホワイト */
--fg-muted:     #A39C92;   /* 補足の文字（黒い地） */
--ink-muted:    #5E5852;   /* 補足の文字（クリームの地） */
--line:         #6B6560;   /* 飾りの線だけ */
--border:       #2B2B27;
--accent:       #C8FF00;   /* サイバーライム */
```

### Typography
```css
--font-display: 'Clash Display', 'Arial Black', 'Noto Sans JP', sans-serif;
--font-body:    'DM Sans', 'Noto Sans JP', sans-serif;
```
- Fontshare CDN: Clash Display 600・700
- Google Fonts CDN: DM Sans 400〜700、Noto Sans JP 400〜900
- どちらも返事を待たずに画面を出し、届いたら差し替える。届くまでは、幅の近いArial Blackが代わる

### Spacing & Motion
```css
--ease: cubic-bezier(0.16, 1, 0.3, 1);  /* 速い立ち上がり・スローアウト */
/* hero title: slideUp 0.8s, stagger 0.08s */
/* parallax: 1画面流すあいだに 12svh 上へ */
/* 触ったときの動き: 200〜350ms、押したとき 60ms で scale .97 */
```

---

## ボタンと配置の決まり（2026-12）

| 項目 | 決まり |
|------|--------|
| ボタンの大きさ | 標準＝文字16px（最初の画面の主ボタン）、小＝文字14px（メニュー）。どちらも高さ48px・太さ700・角丸0 |
| 主ボタン | 蛍光の塗りに黒い文字。1画面に1つ |
| 頭の帯 | 高さ64px（761px以上は72px）。ロゴと「メニュー」を1行に収める。`scroll-padding-top` は帯の高さ＋8px |
| スマホのメニュー | `popover`。蛍光の面がシャッターのように下り、見出しと同じ太い文字が1行ずつせり上がる。1行の高さ72px（横向きなど背の低い画面では48pxまで縮める） |
| 節の間隔 | `--gap-y`：72px（761px以上は112px） |
| 左右の余白 | `--gutter`：画面幅の4%（20〜40px）。帯・見出し・商品・フッターの左端を同じ線にそろえる。中身の幅は1440pxまで |
| 文字の色 | 本文 `--fg`、補足 `--fg-muted`（クリームの地では `--ink-muted`）。`--line` と `--border` は線だけに使う |
| 中を抜いた文字 | 線の色を `color`、中の色を `-webkit-text-fill-color` で持ち、`paint-order: stroke fill` で字画の重なりを隠す |
| その店らしい動き | 流れる帯の文字のドミノ倒し。押した所から右へ70ms以内の間隔で倒れ（全体で約1秒）、逆の順に起きる。手本はUI Moments「Domino Row」 |

---

## 9. Testing Strategy (Visual QA)

| Layer | Scenarios |
|-------|-----------|
| Desktop (1280px) | グリッドブレイク確認、パララックス、4枚目の右端が2枚目とそろう |
| Mobile (360px) | 横スクロールなし、主ボタンが最初の画面に入る、グリッド2カラム化、マーキー速度 |
| アニメーション | ローダー1秒、stagger reveal、マーキーシームレス、帯の文字の倒れる順と起きる順、動きを減らす設定 |
| ホバー | 商品ズーム+グレースケール解除、分類のズーム |
| フォント | Clash Display・DM Sans 正常適用確認 |

---

## 10. Implementation Notes

- **Grain**: 256pxのタイルを繰り返した面を `position:fixed; inset:-128px` で敷き、`animation: grainShift 0.4s steps(1) infinite` でずらしてチラつかせる
- **パララックス**: `animation-timeline: scroll(root)` で、大文字を本文より少し速く上へ動かす。対応しないブラウザでは動かないだけ。下へずらすと、下の文に重なる
- **グリッドオフセット（意図的な非対称）**: 2枚目は `margin-top: 5rem`、4枚目は `grid-column: 3/9; margin-top: 2.5rem`
  - **設計意図**: 上部 Arrivals グリッドは「雑誌的非対称オフセット」（FR-05 / US-02 AC / Key Design Decisions）で、4 枚の**上端**を意図的にズラす。これは「整列＝単調」を避け、エディトリアル誌（Highsnobiety等）のグリッドブレイク感を再現するため
  - **下部 Categories との対比**: 下部 `.cat-grid` は 2 カラム整列（cat-card は全て同一 aspect-ratio・margin なし）で、上のグリッドブレイクとの**意図的なリズム差**を作っている。「上はカオス＝発見感、下は整然＝選びやすさ」というセクション役割の使い分け
  - **FB-017 受領（2026-05-25）**: 「上の写真の高さが揃ってないのは敢えて？」というレビュー指摘あり。**意図的**であり、整列させると本来のコンセプトが崩れるため修正しない判断。将来の同種レビューを抑止するため、index.html の `.arrivals-grid` 周辺に意図を示すコメントを追加
- **マーキー**: 8アイテム（4×2セット）で `translateX(-50%)` アニメ。1セットの幅を画面幅以上にして、広い画面でも継ぎ目を出さない
- **帯のドミノ**: JSが文字を1つずつに分け、押した所から右の見えている文字に順番（`--n`）と逆の順番（`--m`）を振る。倒れ方と起き方はCSSの `transition-delay` だけで決まる
- **写真**: Unsplashの写真を `w`・`h` で切り出し、`srcset` で表示の大きさに合わせる。最初の写真だけ先に、ほかは近づいてから読む

---

## 11. Open Questions

| # | Question | Owner | Due | Status |
|---|----------|-------|-----|--------|
| 1 | 既存 index.html を完全置換するか、このspec.mdから新規実装するか | torifo | 実装開始時 | Open |
| 2 | `design.apparel-street.riumu.net` のDNS設定タイミング | torifo | 後日 | Open |

---

## References

- [spec.md（ナビゲーター）](../spec.md)
- [既存実装](../index.html)
- Font: [Clash Display](https://www.fontshare.com/fonts/clash-display), [DM Sans](https://fonts.google.com/specimen/DM+Sans)
- Inspiration: [Highsnobiety](https://www.highsnobiety.com), [UNDERCOVER](https://undercoverism.com)
