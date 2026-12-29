# esp32-wakeup-sleep

ESP32-S3 向けの USB Remote Wake 最小ライブラリです。
- 必要要件
  - USB-OTG(Tiny USB) があるボード
  - ESP32-S3-WROOM-1で動作確認済

## [1] Arduino IDE で使う（推奨）

1. リポジトリ直下の `esp32-wakeup-sleep-arduino-min.zip` をダウンロードします。
2. Arduino IDE で `スケッチ > ライブラリをインクルード > .ZIP形式のライブラリをインストール` を選び、上の zip を指定します。
3. この方法なら移動作業は不要です（IDE が `Documents/Arduino/libraries` に配置します）。
4. 手動で展開する場合は、展開先を `Documents/Arduino/libraries/esp32-wakeup-sleep` にします。
5. `ファイル > スケッチ例 > ESP32WakeCore > minimal` を開きます。
6. `minimal.ino` の `appSetup() / appLoop() / appOnWakeButton()` を編集して使います。
7. PCとHIDを有線接続 <details><summary>OTGじゃない方です</summary> ![esp32](fig/esp32.png) </details>
8. 使っているボードに変更（例：`Fri3d Badge 2024 (ESP32-S3-WROOM-1)`）
9. USB-ModeをUSB-OTG(Tiny USB)に変更 <details><summary>設定はこちら</summary> ![ide-config](fig/config.png) </details>
10. ボードマネージャー `esp32` (Arduinoじゃない方）
11. 必要なライブラリは適宜インストール
12. 書き込み
13. OTGに接続
14. Windows STARTボタンを右クリック＞デバイスマネージャー＞マウスとそのほかのポインティングデバイス＞HID準拠マウス＞プロパティ <details><summary>イベントのタイムスタンプを確認</summary> 書き込んだ時間になっているはずです．また，電源の管理が表示されていない場合はスリープ解除できません． ![](fig/event.png) </details>
14. `minimal.ino`は，BOOTボタンを押すとスリープから復帰します．

## 配布 zip の中身

- `library.properties`，`LICENSE`
- `src/`（`wake_core.h`，`wake_core.c`）
- `examples/`（`minimal`，`minimal_firebase_wake`）

ソースを変更したら，コミット後にリポジトリ直下で次を実行してzipを作り直します。

```bash
git archive --format=zip --prefix=esp32-wakeup-sleep/ -o esp32-wakeup-sleep-arduino-min.zip HEAD library.properties LICENSE src examples
```

## 最小構成（minimal.ino）
BOOT押下でスリープ解除できます。
- 起動時処理: `appSetup()`
- 通常ループ: `appLoop()`
- BOOT押下で wake 要求後の処理: `appOnWakeButton(bool wakeSent)`

`setup()` / `loop()` 側には、USB HID と Remote Wake の最低限の土台だけを残しています。

## [2] 動作確認できたらFireBase（minimal_firebase_wake.ino）
FireBaseのリアルタイムデータベースを用いて，VPNなしで外出先からスリープ復帰可能  <br>
`ファイル > スケッチ例 > ESP32WakeCore > minimal_firebase_wake` を開きます。

1. Firebase Console側の作成から `/wake/request` とルール設定までの手順は [FireBase 設定方法.md](docs/FireBase%20設定方法.md) を参照してください。

2. AP mode (Wi-Fi setup mode)でESP32に接続
  - SSID: ESP32-Wake-Setup
  - Password: esp32setup
  - URL: http://192.168.4.1/ または http://esp32-wake.local/

3. 入力する．メモっておくと良い

| 入力項目 | 内容 |
| - | - |
| Wi-Fi SSID | YOUR_WI-FI_SSID |
| Wi-Fi Pass | YOUR_WI-FI_PASS |
| FireBase API | YOUR_API |
| FireBase URL | YOUR_URL |
| Username (email) | YOUR_EMAIL |
| Pass | YOUR_PASS |

4. Appleの`ショートカット.app`からスリープ解除できる．
<details><summary><strong> ショートカット.app 設定方法</strong></summary>

FireBaseのRealtimeDatabaseの`/wake/request`を`true`に書き換えると，ESP32がスリープを解除する．方法は2つある．

> **注意: `Permission denied` になる場合**  <br>
> idTokenを含む長いURLを「テキスト」アクションで作って`URLの内容を取得(Get contents of URL)`に渡すと，送信前にURLの後ろが切れて認証に失敗する．  <br>
> 長いURLは「URL」アクション（青いリンクのアイコン）で組み立てる．詳しくは[記事](https://note.com/s9ma/n/n531004e68c52)を参照．

#### 方法A: ショートカットだけで行う（この手順全体での動作は未確認）

1. `URLの内容を取得`で`https://identitytoolkit.googleapis.com/v1/accounts:signInWithPassword?key=YOUR_API`にPOSTする（本文はJSONで`email`，`password`，`returnSecureToken`=`true`）
2. 結果から`idToken`の値を取り出す
3. 「URL」アクションに`YOUR_URL/wake.json?auth=`と`idToken`を続けて入れる
4. `URLの内容を取得`の入力を3のURLにし，方法をPATCH，本文をJSONで`request`=`true`（ブール値）にする

#### 方法B: [Scriptable](https://apps.apple.com/jp/app/scriptable/id1405459188) を使う

- ① Scriptable.app:
    - アプリをインストール
    - 以下のスクリプトを作成
    - ```
      const url = String(args.shortcutParameter || "").trim();

      const req = new Request(url);
      req.method = "PUT";
      req.headers = { "Content-Type": "application/json" };
      req.body = "true";

      const body = await req.loadString();
      Script.setShortcutOutput(body);
      Script.complete();
      ```
  > やっていること:  <br>
  > PUT `完成URL`  <br>
  > Content-Type: `application/json`  <br>
  > body: `true`  <br>

- ② Shortcuts.app:
  - ショートカットをダウンロードまたは作成
    - ショートカットファイルは[こちら](./examples/minimal_firebase_wake/sleep_wake_sample.shortcut) <details><summary><strong>ショートカットの中身はこちら</strong></summary>
      | ![sc1](fig/sc1.png) | ![sc2](fig/sc2.png) | ![sc3](fig/sc3.png) |
      | - | - | - |
      </details>
  - `YOUR_API`, `YOUR_URL`, `YOUR_EMAIL`, `YOUR_PASS` を自分のモノに置き換える 
  - Scriptable の  Run `FireBase` with  の部分を①で作成したコードにする
  > やっていること  <br>
  > AuthでidToken取得  <br>
  > → Textで完成URLを作る  <br>
  > → Scriptable Run Script の Parameter にTextを渡す

</details>

5. ショートカットを実行するとスリープ解除

---

## Public API

- `esp_err_t wake_init(void);`
- `void wake_usb_on_suspend(bool remote_wakeup_en);`
- `void wake_usb_on_resume(void);`
- `uint32_t wake_usb_get_suspend_seq(void);`
- `wake_state_t wake_get_state(void);`
- `bool wake_trigger(void);`

## 補足

- `idf_boot_button_wake_test/` は ESP-IDF 用の動作確認プロジェクトで、Arduino での利用には不要です。
