# iPhoneのショートカットの設定

Firebaseの `/wake/request` を `true` に書き換えるショートカットを作ります。先に [Firebase版の設定](firebase.md) を終え、Firebase Consoleからスリープを解除できることを確認してください。

| 方法 | 必要なアプリ | 動作確認 |
| - | - | - |
| [A. Scriptableを使う](#a-scriptableを使う) | ショートカット、Scriptable | 確認済み |
| [B. ショートカットだけで行う](#b-ショートカットだけで行う) | ショートカット | 手順全体では未確認 |

どちらの方法でも、次の値を使います。

| 表記 | 値 |
| - | - |
| `YOUR_API` | FirebaseのAPIキー |
| `YOUR_URL` | データベースのURL（末尾の `/` は付けない） |
| `YOUR_EMAIL` | Firebaseに追加したユーザーのメールアドレス |
| `YOUR_PASS` | そのユーザーのパスワード |

## A. Scriptableを使う

1. [Scriptable](https://apps.apple.com/jp/app/scriptable/id1405459188) をインストールし、`FireBase` という名前で次のスクリプトを作ります。

   ```javascript
   const url = String(args.shortcutParameter || "").trim();

   const req = new Request(url);
   req.method = "PUT";
   req.headers = { "Content-Type": "application/json" };
   req.body = "true";

   const body = await req.loadString();
   Script.setShortcutOutput(body);
   Script.complete();
   ```

2. iPhoneで[サンプルのショートカット](https://github.com/9mada4/esp32-wakeup-sleep/raw/main/examples/minimal_firebase_wake/sleep_wake_sample.shortcut)をダウンロードして開きます。
3. `YOUR_API`、`YOUR_URL`、`YOUR_EMAIL`、`YOUR_PASS` を自分の値に置き換えます。
4. 最後のScriptableのアクションで、手順1のスクリプトを選びます。
5. PCをスリープさせ、ショートカットを実行します。10秒ほどでPCが起きれば成功です。

<details><summary>ショートカットの中身</summary>

メールアドレスとパスワードでログインしてidTokenを取得し、書き込み先のURLを組み立ててScriptableに渡します。

| 1. 値の設定 | 2. ログイン | 3. 書き込み |
| - | - | - |
| ![値の設定](../fig/sc1.png) | ![ログイン](../fig/sc2.png) | ![書き込み](../fig/sc3.png) |

</details>

## B. ショートカットだけで行う

1. `URLの内容を取得` でログインします。

   | 項目 | 値 |
   | - | - |
   | URL | `https://identitytoolkit.googleapis.com/v1/accounts:signInWithPassword?key=YOUR_API` |
   | 方法 | POST |
   | 本文（JSON） | `email`：`YOUR_EMAIL`、`password`：`YOUR_PASS`、`returnSecureToken`：`true`（ブール値） |

2. `辞書の値を取得` で、結果から `idToken` の値を取り出します。
3. **`URL` アクション**に `YOUR_URL/wake.json?auth=` と入力し、続けて `idToken` の値を挿入します。`テキスト` アクションは使わないでください。
4. もう一つ `URLの内容を取得` を追加して書き込みます。

   | 項目 | 値 |
   | - | - |
   | URL | 手順3の `URL` |
   | 方法 | PATCH |
   | 本文（JSON） | `request`：`true`（ブール値） |

## Permission deniedになるとき

長いURLを `テキスト` アクションで作って `URLの内容を取得` に渡すと、送信前にURLの後ろが切れ、認証に失敗することがあります。`URL` アクション（青いリンクのアイコン）で組み立ててください。詳しくは[原因を調べた記事](https://note.com/s9ma/n/n531004e68c52)にまとめています。

`URL` アクションを使っても失敗する場合は、[データベースのルール](firebase.md#データベースのルール)を確認してください。
