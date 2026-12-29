# idf_boot_button_wake_test

BOOTボタン（GPIO0）によるUSBスリープ解除を、ESP-IDFだけで確認するためのプロジェクトです。Arduinoで使う場合は不要です。

## 動作

- `wake_init()` でTinyUSBを初期化します。
- BOOTボタンを押すと、PCに接続済みでスリープ中の場合だけ解除を試みます。
- PCが解除を許可していない場合（`remote_wakeup_allowed=0`）も試み、結果をログに出します。
- USBの状態を定期的にログに出します。

## ビルドと書き込み

リポジトリ直下で実行します。`/dev/cu.usbmodemXXXX` は、書き込み用の端子のポート名に置き換えてください。

```bash
. ~/esp/esp-idf/export.sh
cd idf_boot_button_wake_test
idf.py set-target esp32s3
idf.py -p /dev/cu.usbmodemXXXX flash monitor
```

書き込みにはUSB to Serial側の端子、スリープ解除の確認にはOTG側の端子を使います。
