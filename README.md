# narow HQ ブランドキット

narow HQ の組織ロゴ・アイコン・アニメーションと、その使い方です。
このチームが GitHub に公開するものには、このキットのロゴと製品アイコンを付けます。

## ファイル

| 場所 | 内容 |
|---|---|
| `logo/narow-logo-wide-*.png / .svg` | 横長ロゴ。濃い背景用（-dark）・淡い背景用（-light）・透過の背景切替版（-for-dark-transparent / -for-light-transparent） |
| `logo/narow-icon-b-*.png / .svg` | 正方形アイコン（1024px）。同上の4種。GitHubアバターは `narow-icon-b-dark-1024.png` を使用 |
| `logo/narow-logo-overview.png` | ロゴ一覧（全パターンの見本） |
| `logo/narow-logo-guide.png` | 使い方の説明1枚 |
| `anim/narow-logo-anim-final-dark.mp4 / -light.mp4` | ロゴアニメーション（4.0秒・1920×1080・30fps・無音）。`-last.png` は最後のコマ |
| `docs/profile-readme-design-intent.md` | 組織プロフィールページの設計意図（誰に何を届けどう動いてもらうか） |

## 色

| 名前の通り | 濃い背景用 Mint | 淡い背景用 Mint on Light | 濃紺 |
|---|---|---|---|
| HEX | `#00C2A8` | `#00A08A` | 濃紺（ロゴの地色） |

## 書体

英文字は **Syne**（SIL OFL 1.1）で組んでいます。ロゴ画像は書き出し済みなので、そのまま使ってください。文字を組む必要がある場合のみ同フォントを用います。

## README にロゴを置く（ライト/ダーク自動切替）

GitHub の README はテーマ切替に対応するため、`<picture>` で透過版2枚を差し替えます。

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/narow-hq/brand/main/logo/narow-logo-wide-for-dark-transparent.png">
  <img src="https://raw.githubusercontent.com/narow-hq/brand/main/logo/narow-logo-wide-for-light-transparent.png" alt="narow HQ" width="560">
</picture>
```

## チームの決まりごと

- **公開リポジトリには、組織ロゴ（先頭）と製品アイコンを大きく付ける。** これはこのチームの形式であり、読み手が「どこで作られたものか」を一目で判別するための標識です
- 製品アイコンはプロダクトごとに `brand` へ追加します。PAL セールノートのアイコンは確定作業中です（ILRO、2026年12月5日頃確定予定）。確定までの間は組織ロゴのみを付けます

## ライセンス

- ロゴ・アイコン・画像・動画などのブランド資産: **CC BY 4.0**（出典として https://github.com/narow-hq/brand を明記してください）
- 文中のスニペット・ドキュメント類: **MIT**

第三者の書体 Syne は SIL OFL 1.1 の許諾に従います（フォントファイル自体は本キットに含まれません）。
