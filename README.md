# Claude Code 日本語LP

ダークエディトリアル路線の Claude Code 一枚LP。`/design` スキルで [synchronized.studio](https://synchronized.studio/) を解析した `DESIGN.md` を元に構築。

## デモを見る

GitHub Pages を有効化すると公開URLで閲覧できます:

1. このリポジトリの **Settings → Pages** を開く
2. **Source** を `Deploy from a branch` に
3. **Branch** を `main` / `(root)` に設定して **Save**
4. 1〜2 分後、`https://sinjorjob.github.io/claude-code-lp/` で公開

## ローカルで開く

```bash
git clone https://github.com/sinjorjob/claude-code-lp.git
cd claude-code-lp
start index.html   # Windows
open index.html    # macOS
```

## 含まれるもの

- `index.html` — 単一ファイルLP（インラインCSS + 小さな JS）
  - ローディング 0% → 100% カウンター
  - スクロールリビール（IntersectionObserver）
  - 数値カウントアップ
  - カスタムカーソル（PC のみ）
  - 2本のマーキー（順 / 逆）
  - `prefers-reduced-motion` 完全対応

## デザインアーキタイプ

- **ベース**: Synchronized Studio 風ダークエディトリアル（off-black `#0A0A0B`、巨大ディスプレイ、italic emphasis、編集的非対称）
- **Claude Code 識別子**: warm accent `#E8C9A0`、ターミナル `$` プロンプト、`▍` キャレット、Anthropic の `ANTHROP\C` Easter egg
- **タイポ**: Inter Tight + Noto Sans JP（和欧混植）
- **斜体**: 英単語は本物の italic、日本語は warm color + weight 600

## ライセンス

MIT — ご自由にどうぞ。

## 注記

- これは **架空のランディングページ** です。Claude Code は Anthropic の実プロダクトですが、本LPは公式制作物ではありません。
- 画像・ロゴは使用していません（手描き SVG のみ）。
