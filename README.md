# mag-scan-tool

MAG-SCAN 本体をスマホ（Android の Chrome）から USB で操作するための Web ページです。
GitHub Pages で公開しています。

- `index.html` : ツールの入口
- `connect_test.html` : 接続テスト（Web Serial / WebUSB で本体とつながるかの確認、書き込みモードへの切り替え）
- `flash.html` : ファーム書き込み（UF2 を WebUSB の PICOBOOT で書き込む。消去→後ろから書き込み→照合→再起動）
- `picoboot_test.html` : 書き込み口テスト（書き込みモードの本体の PICOBOOT に WebUSB でつながるかの確認。読むだけ）

このリポジトリには Web ページだけを置きます。
