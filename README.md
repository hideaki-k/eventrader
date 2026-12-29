# eventrader

人生を面白くするイベントを見逃さないための一覧ページです。

- `index.html`: 表示ページ（GitHub Pages）
- `data/events.json`: イベント一覧。日付は日本時間の `YYYY-MM-DD`
- `data/interests.json`: 興味のあるジャンルと表示順。`icon` は `medal` `shoe` `book` `factory` `telescope` `compass` `star`、`color` は `#rrggbb`

このリポジトリは公開されています。個人的なメモや予定は入れないでください。

## events.json の項目

| 項目 | 内容 |
|---|---|
| `genre` | `interests.json` の `id` |
| `dates` | 開催日の `[開始日, 終了日]` を並べたもの。過ぎた回は自動で隠れる |
| `schedule` | 定期運航など、日付を並べられないときの説明 |
| `watch` | `true` なら次回発表待ち |
| `open` / `close` | 申込やチケット販売の開始日と締切日 |
| `url` / `source` | 公式ページと、情報の確認に使った別ページ |
| `checked` | 最後に情報を確認した日 |

## 手元で見る

`python3 -m http.server` を実行して `http://localhost:8000` を開きます。
