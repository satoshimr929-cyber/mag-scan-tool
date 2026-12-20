# mag-scan-tool

MAG-SCAN 本体をスマホ（Android の Chrome）から USB で操作するための Web ページです。
GitHub Pages で公開しています。

- `index.html` : ツールの入口
- `settings.html` : 設定（WebUSB で本体の USB シリアルにつなぎ、表示・LED・色・感度・音を読み書きする。ファーム更新も同じページでできる。切れたら自動でつなぎ直す。本体ファーム v6 以降、特大以上の文字は v8 以降、補正の測定は v9 以降。補正の測定は測る順番を「標準」と「12×4mm 30点」から選べ、記録は順番ごとに分けてスマホに残る）
- `mini.html` : MAG-SCAN mini の補正の測定とファーム更新 v2（WebUSB で mini の USB シリアル（CH340）につなぐ。治具で柱10〜50・各10点の計50点を測って CSV に保存し、ゼロ合わせも送れる（mini ファーム v2.5 以降）。ファーム更新は .bin を STM32 の ROM ブートローダーで書き込む（`!boot!` で自動、または BOOT ボタンで手動。ファームの分だけ消去して保存したゲインは残す）。書き込みの部分は mag-scan-mini-usb の書き込みページと同じ）
- `connect_test.html` : 接続テスト（Web Serial / WebUSB で本体とつながるかの確認、書き込みモードへの切り替え）
- `flash.html` : ファーム書き込み v2（「書き込みモードへ」で本体を切り替え、UF2 を WebUSB の PICOBOOT で書き込む。消去→後ろから書き込み→照合→再起動）
- `picoboot_test.html` : 書き込み口テスト（書き込みモードの本体の PICOBOOT に WebUSB でつながるかの確認。読むだけ）

このリポジトリには Web ページだけを置きます。

## 更新するときの決まり

- settings.html と flash.html は見出しの下に「更新日」を出している。ページを変えたら、その日付も書き換える（スマホで古いページが残っていないか確かめるため）。
