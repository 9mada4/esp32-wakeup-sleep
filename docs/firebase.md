# Firebase版の設定

`minimal_firebase_wake` は、Firebase Realtime Databaseの `/wake/request` を10秒ごとに確認します。値が `true` ならPCのスリープを解除し、`false` に戻します。

先に [README](../README.md) の手順4まで進め、`minimal` でスリープを解除できることを確認してください。

## 1. Firebaseを準備する

### プロジェクトとデータベース

1. [Firebase Console](https://console.firebase.google.com/) でプロジェクトを作成します。Google アナリティクスは無効でかまいません。
2. 左メニューの `Database と Storage > Realtime Database` でデータベースを作成します。リージョンは近い場所、セキュリティルールは `ロックモード` を選びます。
3. `データ` タブで、次の値を追加します。

   ```text
   wake
   └─ request: false
   ```

4. 画面に表示されるデータベースのURL（`https://` から始まるもの）を控えます。

### ログイン用のユーザー

1. 左メニューの `セキュリティ > Authentication` を開き、`始める` を押します。
2. `ログイン方法` で `メール / パスワード` を有効にします。
3. `ユーザー` タブで、メールアドレスとパスワードを決めてユーザーを追加します。ESP32とiPhoneからのログインだけに使うので、ほかで使っているパスワードは避けてください。

### データベースのルール

Realtime Databaseの `ルール` タブを次の内容に置き換え、公開します。

```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "wake": {
      "request": {
        ".read": "auth != null",
        ".write": "auth != null",
        ".validate": "newData.isBoolean() || (newData.isNumber() && (newData.val() == 0 || newData.val() == 1))"
      }
    }
  }
}
```

このルールでは、プロジェクトにログインできる全員が読み書きできます。追加したユーザーだけに絞るには、2か所の `auth != null` を `auth.uid === 'ユーザーのUID'` に変えます。UIDはAuthenticationの `ユーザー` タブで確認できます。

### APIキー

1. `プロジェクトの設定 > 全般` を開きます。
2. `マイアプリ` にアプリがなければ、`</>`（ウェブ）を選んで登録します。
3. 表示された `apiKey` を控えます。

## 2. ESP32に書き込む

`ファイル > スケッチ例 > ESP32WakeCore > minimal_firebase_wake` を開き、[READMEの手順2](../README.md#2-書き込む)と同じ設定で書き込みます。

## 3. ESP32に接続情報を入力する

1. 初回起動時、ESP32は設定用のWi-Fiを出します。スマートフォンやPCから接続してください。

   | 項目 | 値 |
   | - | - |
   | SSID | `ESP32-Wake-Setup` |
   | パスワード | `esp32setup` |

2. ブラウザで <http://192.168.4.1/> を開きます。<http://esp32-wake.local/> でも開けます。
3. すべての項目を入力し、`Save to NVS and restart` を押します。

   | 画面の項目 | 入力する値 |
   | - | - |
   | `wifi_ssid` | 自宅などのWi-FiのSSID |
   | `wifi_password` | そのWi-Fiのパスワード |
   | `api_key` | 控えたAPIキー |
   | `database_url` | 控えたデータベースのURL |
   | `user_email` | 追加したユーザーのメールアドレス |
   | `user_password` | そのユーザーのパスワード |

再起動後にWi-Fiへ接続できると、設定用のWi-Fiは消えます。

## 4. 動作を確認する

1. ESP32のOTG用の端子をPCに接続し、PCをスリープさせます。
2. Firebase Consoleで `/wake/request` を `true` に変えます。
3. 10秒ほどでPCが起き、値が `false` に戻れば成功です。

続けて [iPhoneのショートカット](ios-shortcut.md) を設定します。

## 接続情報を変更する

RSTボタンを押して離し、すぐにBOOTボタンを押し続けると、設定用のWi-Fiが再び出ます。BOOTを押したままRSTを離すと書き込みモードになるので、順番に注意してください。

## うまくいかないとき

| 症状 | 確認すること |
| - | - |
| 設定後も `ESP32-Wake-Setup` が出る | 起動時に20秒以内でWi-Fiに接続できなかった状態です。SSIDとパスワードを確認し、保存し直してください。一時的な電波の問題なら、RSTで再起動します |
| `true` にしても起きない | BOOTボタンでは起きるか、入力した接続情報が正しいか |
| スリープしてもすぐに起きる | `/wake/request` が `true` のままになっていないか。PCが起きている間に `true` を送ると、値は残り、次にスリープしたときに解除されます。`false` に戻してください |

書き込み用の端子を接続し、シリアルモニタを115200bpsで開くと、接続やFirebaseのエラーを確認できます。

## 注意

- 設定用のWi-Fiのパスワードは公開されている固定値です。設定画面のHTMLには保存済みのパスワードも含まれるため、設定は信頼できる場所で行ってください。
- 接続情報は、ESP32のフラッシュメモリに暗号化せずに保存します。
- サンプルを簡単にするため、Firebaseとの通信でサーバー証明書を検証していません（`setInsecure()`）。
- APIキー、パスワード、idTokenを、公開リポジトリやスクリーンショットに含めないでください。
