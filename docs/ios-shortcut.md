# iPhoneのショートカットの設定

Firebaseの `/wake/request` を `true` に書き換えるショートカットを作ります。使うのは、iPhoneに最初から入っている「ショートカット」アプリだけです。

先に [Firebase版の設定](firebase.md) を終え、Firebase Consoleからスリープを解除できることを確認してください。

ショートカットは2つに分けます。

| 名前 | 役割 |
| - | - |
| `wake-token` | APIキーやパスワードなど、4つの値を保存する |
| `sleep wake` | `wake-token` から値を受け取り、Firebaseに書き込む |

値を分けておくと、`sleep wake` を人に見せたり共有したりしても、パスワードは含まれません。**`wake-token` は共有しないでください。**

## 1. wake-tokenを作る

1. 新しいショートカットを作り、名前を `wake-token` にします。
2. `辞書` アクションを追加し、次の4つをテキストとして入力します。

   | キー | 値 |
   | - | - |
   | `YOUR_API_KEY` | FirebaseのAPIキー |
   | `YOUR_EMAIL` | Firebaseに追加したユーザーのメールアドレス |
   | `YOUR_PASS` | そのユーザーのパスワード |
   | `YOUR_URL` | データベースのURL（末尾の `/` は付けない） |

   キーは表のとおりに入力し、右側の値だけを自分のものにします。

3. `停止して出力` アクションを追加し、出力に `辞書` を指定します。

## 2. sleep wakeを作る

新しいショートカットを作り、名前を `sleep wake` にして、次の順にアクションを追加します。画像は英語表示の例です。

### 値を受け取ってログインする

1. `ショートカットを実行` で `wake-token` を選びます。
2. `辞書の値を取得` を4つ追加し、`YOUR_API_KEY`、`YOUR_EMAIL`、`YOUR_PASS`、`YOUR_URL` の値を取り出します。4つとも、入力は手順1の `ショートカットの結果` にします。
3. `URLの内容を取得` を追加し、次のように設定します。

   | 項目 | 値 |
   | - | - |
   | URL | `https://identitytoolkit.googleapis.com/v1/accounts:signInWithPassword?key=` に続けて `YOUR_API_KEY` の値 |
   | 方法 | `POST` |
   | 本文を要求 | `JSON` |
   | `email`（テキスト） | `YOUR_EMAIL` の値 |
   | `password`（テキスト） | `YOUR_PASS` の値 |
   | `returnSecureToken`（ブール値） | `true` |

4. `辞書の値を取得` で、手順3の結果から `idToken` の値を取り出します。

### trueを書き込む

5. `テキスト` に、`YOUR_URL` の値、`/wake/request.json?auth=`、`idToken` の値を続けて入れます。
6. **`URL` アクション**を追加し、手順5のテキストを入れます。このアクションを省くと、長いURLが途中で切れて `Permission denied` になります。
7. もう一つ `テキスト` を追加し、`true` とだけ入力します。
8. `URLの内容を取得` を追加し、次のように設定します。

   | 項目 | 値 |
   | - | - |
   | URL | 手順6の `URL` |
   | 方法 | `PUT` |
   | 本文を要求 | `ファイル` |
   | ファイル | 手順7のテキスト |

| 手順1〜3 | 手順3〜6 | 手順6〜8 |
| - | - | - |
| ![wake-tokenから値を取り出し、ログイン先のURLを組み立てる](../fig/sc1.png) | ![ログインしてidTokenを取り出し、書き込み先のURLを作る](../fig/sc2.png) | ![trueをPUTで書き込む](../fig/sc3.png) |

画像の `ID_TOKEN_LIST`、`ID_TOKEN`、`update_URL` は、前の手順の結果に付けた名前です。変えなくても動作は同じです。

## 3. 動作を確認する

1. ESP32のOTG用の端子をPCに接続し、PCをスリープさせます。
2. `sleep wake` を実行します。初回は、通信や `wake-token` の実行の許可を求められたら許可します。
3. 結果に `true` が表示され、10秒ほどでPCが起きれば成功です。

## うまくいかないとき

| 症状 | 確認すること |
| - | - |
| `Permission denied` | 手順6の `URL` アクションを通しているか、[データベースのルール](firebase.md#データベースのルール)が正しいか |
| `Auth token is expired` など認証のエラー | 毎回手順1から実行しているか。idTokenは1時間で切れます |
| ログインに失敗する | `wake-token` のAPIキー、メールアドレス、パスワードが正しいか |
| `true` が返るのにPCが起きない | [Firebase版の「うまくいかないとき」](firebase.md#うまくいかないとき)を参照 |

長いURLが切れる原因は、[調べた結果をまとめた記事](https://note.com/s9ma/n/n531004e68c52)で説明しています。
