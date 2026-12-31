# OGP画像とアイコンの元データ

PNG と ICO は直接編集せず、SVG を直してから書き出す。

| 元データ              | 書き出し先                                                                           |
| --------------------- | ------------------------------------------------------------------------------------ |
| `design/og.svg`       | `public/images/OGP/og.png`（1200×630）                                               |
| `design/app-icon.svg` | `public/favicon/` の `apple-touch-icon.png`（180px）、`icon-192.png`、`icon-512.png` |
| `public/favicon.svg`  | `public/favicon.ico`（16・32・48px）                                                 |

- `og.svg` の書体は Dela Gothic One と Noto Sans JP。両方をインストールした環境で書き出す（ないと別の書体に置き換わる）。
- 書き出し例: `google-chrome --headless --screenshot=og.png --window-size=1200,630 --hide-scrollbars design/og.svg`
- 画像の文言を変えたら、`src/data/seo.yml` の `ogImageAlt` も合わせる。
- SNS は画像をキャッシュするため、差し替えてもしばらく古い画像が出ることがある。
