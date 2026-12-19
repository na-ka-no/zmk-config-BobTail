BobTail/BobTailESC専用ファームウェアリポジトリ（従来のファーム）
forkしてから使用してください。

## お知らせ（2026年12月）

新しいファーム「BobTail Firmware」と、ブラウザで使う設定アプリ「TailTune」を公開しました。
2026 年 12 月から、お届けするキーボードのファームを順番に新しいファームへ切り替えています。

- 新しいファーム：https://github.com/na-ka-no/BobTail-Firmware
- 設定アプリ TailTune：https://na-ka-no.github.io/BobTail-Firmware/
- 見分け方・新しいファームへの移し方・元に戻す方法：https://note.com/na__ka__no/n/nd1b707016b91

このリポジトリ（従来のファーム）は、これからも残します。
ZMK Studio や Keymap Editor でキーマップを変えたい方や、新しいファームで不具合があって元に戻したい方は、引き続きこちらを使ってください。
従来のファームでは、PC の Bluetooth の一覧に「BobTail」と表示されます。

## 書き込み済みのファイル（BobTail・BobTailESC）

`firmware` フォルダに置いてあります。ファイルを開いて「Download raw file」でダウンロードできます。

- 右手：`firmware/BobTail_R-seeeduino_xiao_ble-zmk.uf2`
- 左手：`firmware/BobTail_L-seeeduino_xiao_ble-zmk.uf2`
- 設定の初期化：`firmware/settings_reset-seeeduino_xiao_ble-zmk.uf2`

書き込むときは、左右それぞれ「設定の初期化 → 右手用（または左手用）」の順に書き込み、PC とペアリングし直してください。

## メモ

- トラックボールのドライバは `na-ka-no/zmk-pmw3610-driver` の `main` ブランチを使っています（新しいファームは `zephyr-4.1` ブランチ）。
