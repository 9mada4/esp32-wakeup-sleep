# esp32-wakeup-sleep

ESP32-S3をUSBマウスとしてPCに接続し、スリープを解除するArduinoライブラリです。

| サンプル | できること | 必要なもの |
| - | - | - |
| `minimal` | ボードのBOOTボタンでPCのスリープを解除 | ESP32-S3ボード |
| `minimal_firebase_wake` | 外出先のiPhoneやAIエージェントからPCのスリープを解除（VPN不要） | 上記に加えてWi-Fi、Firebaseのアカウント |

まず `minimal` でスリープ解除を確認し、そのあとFirebase版に進んでください。

## 必要なもの

- USB-OTG（TinyUSB）に対応したESP32-S3ボード（ESP32-S3-WROOM-1で動作確認済み）
- データ通信ができるUSBケーブル
- Arduino IDE

以下の手順は、USB端子が2つ（書き込み用とOTG用）あるボードとWindowsを例にしています。

<details><summary>ボードの端子を見る</summary>

「USB to Serial」が書き込み用、「USB&OTG」がスリープ解除用の端子です。

![ESP32-S3ボードの端子](fig/esp32.png)

</details>

## 使い方

### 1. インストールする

1. Arduino IDEのボードマネージャーで `esp32`（Espressif Systems）をインストールします。`Arduino ESP32 Boards` ではありません。
2. [esp32-wakeup-sleep-arduino-min.zip](https://github.com/9mada4/esp32-wakeup-sleep/raw/main/esp32-wakeup-sleep-arduino-min.zip) をダウンロードします。
3. `スケッチ > ライブラリをインクルード > .ZIP形式のライブラリをインストール` でzipを選びます。

ほかのライブラリを追加する必要はありません。

### 2. 書き込む

1. **書き込み用**の端子とPCを接続します。
2. `ファイル > スケッチ例 > ESP32WakeCore > minimal` を開きます。
3. `ツール` メニューで次のように設定します。

   | 項目 | 設定 |
   | - | - |
   | ボード | 使っているボード（例：`Fri3d Badge 2024 (ESP32-S3-WROOM-1)`） |
   | USB Mode | `USB-OTG (TinyUSB)` |
   | USB CDC On Boot | `Disabled` |

   <details><summary>設定画面の例</summary>

   Flash SizeやPSRAMは、使っているボードに合わせてください。

   ![Arduino IDEの設定例](fig/config.png)

   </details>

4. スケッチを書き込みます。

### 3. Windowsの設定を確認する

1. **OTG用**の端子とPCを接続します。
2. スタートボタンを右クリックして `デバイス マネージャー` を開きます。
3. `マウスとそのほかのポインティング デバイス` から、ESP32の `HID 準拠マウス` のプロパティを開きます。

   同じ名前が複数あるときは、`イベント` タブの時刻がESP32を接続した時刻と合うものを選びます。

   <details><summary>イベントタブの例</summary>

   ![イベントタブのタイムスタンプ](fig/event.png)

   </details>

4. `電源の管理` タブで、`このデバイスで、コンピューターのスタンバイ状態を解除できるようにする` をオンにします。

### 4. スリープ解除を試す

PCをスリープさせ、ボードのBOOTボタンを押します。PCが起きれば成功です。

### 5. iPhoneから解除できるようにする（任意）

1. [Firebase版の設定](docs/firebase.md)：Firebaseの準備と、ESP32への書き込み
2. [iPhoneのショートカットの設定](docs/ios-shortcut.md)：外出先から解除する操作の作成

応用として、[AIエージェントからPCを起こす例](docs/ai-agent.md)もあります。

## うまくいかないとき

| 症状 | 確認すること |
| - | - |
| `HID 準拠マウス` が増えない | OTG用の端子に接続しているか、USB Modeが `USB-OTG (TinyUSB)` か |
| `電源の管理` タブがない | 別のマウスのプロパティを開いていないか。ESP32のものにタブがなければ、その状態ではスリープ解除できません |
| BOOTを押しても起きない | `電源の管理` の設定がオンか、スリープ中もUSB端子に給電されているか。別のUSB端子も試してください |

スリープ解除を許可されているデバイスは、コマンドプロンプトで `powercfg /devicequery wake_armed` を実行すると確認できます。

Firebase版の症状は [Firebase版の設定](docs/firebase.md#うまくいかないとき) を参照してください。

## 自分のスケッチで使う

`minimal.ino` の次の関数に処理を追加します。USBの初期化とBOOTボタンの処理は、`setup()` と `loop()` に入っています。

| 関数 | 呼ばれるとき |
| - | - |
| `appSetup()` | 起動時に1回 |
| `appLoop()` | `loop()` のたび |
| `appOnWakeButton(bool wakeSent)` | BOOTボタンを押してスリープ解除を試みたあと |

ライブラリの関数は [src/wake_core.h](src/wake_core.h) で宣言しています。

| 関数 | 内容 |
| - | - |
| `esp_err_t wake_init(void)` | 初期化する |
| `bool wake_trigger(void)` | スリープ解除を要求する。PCがスリープ中でなければ `false` を返す |
| `wake_state_t wake_get_state(void)` | 接続、スリープ、解除許可の状態を返す |
| `void wake_usb_on_suspend(bool remote_wakeup_en)` | PCがスリープしたことを伝える（USBイベントから呼ぶ） |
| `void wake_usb_on_resume(void)` | PCが復帰したことを伝える（USBイベントから呼ぶ） |
| `uint32_t wake_usb_get_suspend_seq(void)` | スリープを検出した回数を返す |

## リポジトリの構成

| 場所 | 内容 |
| - | - |
| `src/` | ライブラリ本体 |
| `examples/` | Arduinoのサンプル |
| `docs/` | Firebase版、ショートカット、AIエージェントの設定手順 |
| `idf_boot_button_wake_test/` | [ESP-IDF用の動作確認プロジェクト](idf_boot_button_wake_test/README.md)（Arduinoで使う場合は不要） |
| `esp32-wakeup-sleep-arduino-min.zip` | Arduino IDE用の配布ファイル |

<details><summary>配布用zipの作り直し方（開発者向け）</summary>

`src/` や `examples/` を変更したら、コミット後にリポジトリ直下で実行します。

```bash
git archive --format=zip --prefix=esp32-wakeup-sleep/ -o esp32-wakeup-sleep-arduino-min.zip HEAD library.properties LICENSE src examples
```

</details>

## ライセンス

[Apache License 2.0](LICENSE)
