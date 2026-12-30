# 既読から何分？

好きな人、上司、元恋人、母…。メッセージを既読にしてから、何分後に返すのが正解？
返信のちょうどいいタイミングを当てる、ブラウザで遊べる無料ゲームです。

▶ **遊ぶ：https://gunhana.com/kidoku/**

## ファイル

- `index.html` … ゲーム本体
- `scenes.js` … 場面のデータ（ここに書き足すと場面が増える）
- `ogp.png` / `icon.png` … SNSのカード画像とアイコン（`tools/make_ogp.py` で作成）

## ほかの言語（英語・中国語・韓国語）

- 最初の画面のボタン（`data-gh-lang`）で切りかわる。`lang/` と `howto/<言語>/` は道具で作った物なので、手で直さない。
- 訳の元は `アプリ/tools/lang/dict/kidoku-game/`。作り方は `アプリ/tools/lang/書き方.md`。文や遊び方を変えたら、訳も足して作り直す。
- `lang/` の書体は Google Fonts の物（SIL Open Font License 1.1 など。作者と出どころは `lang/LICENSE.txt`）。
