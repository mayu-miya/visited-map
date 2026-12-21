# 行った場所の記録

行ったことのある世界の国と日本の都道府県を、地図をタップして記録するWebアプリです。
Googleでログインすると、記録がクラウド（Firebase）に保存され、スマホとPCのどちらからでも同じ記録が見られます。
ログインしていないときは、その端末のブラウザに保存されます（あとでログインすると、アカウントに移されます）。

## ファイル

| ファイル | 内容 |
|---|---|
| `index.html` | アプリ本体 |
| `data.json` | 世界地図・日本地図のデータ |
| `firebase-config.js` | Firebase の設定（自分のプロジェクトの値を入れる） |
| `firestore.rules` | データベースのルール（本人だけが自分の記録を読み書きできる） |
| `manifest.webmanifest`、`icon-*.png` | スマホのホーム画面に追加したときのアプリ名とアイコン |

## はじめの設定（1回だけ、15分ほど）

### 1. Firebase プロジェクトを作る
1. https://console.firebase.google.com/ を開き、Googleアカウントでログインする
2. 「プロジェクトを作成」→ 名前は何でもよい（例：`visited-map`）。Googleアナリティクスはオフでよい
3. 料金プランは無料の **Spark プラン** のままで大丈夫です

### 2. Googleログインを有効にする
1. 左メニュー「構築」→「Authentication」→「始める」
2. 「Sign-in method」タブ →「Google」→「有効にする」→ サポートメールを選んで保存

### 3. データベース（Firestore）を作る
1. 左メニュー「構築」→「Firestore Database」→「データベースの作成」
2. ロケーションは `asia-northeast1`（東京）がおすすめ。「本番環境モード」で作成
3. 「ルール」タブを開き、このフォルダの `firestore.rules` の中身をまるごと貼り付けて「公開」

### 4. Webアプリを登録して設定値をもらう
1. プロジェクトの概要の横の歯車 →「プロジェクトの設定」→ 下の「マイアプリ」で `</>`（ウェブ）を選ぶ
2. ニックネームを入れて登録（Firebase Hosting はチェック不要）
3. 表示される `firebaseConfig = { apiKey: ..., ... }` の中身を、`firebase-config.js` に貼り付ける

> この設定値はWebページに載せても問題ない識別子です。記録はルール（手順3）で守られ、本人しか読み書きできません。

### 5. 公開する（GitHub Pages）
1. このフォルダの中身を GitHub のリポジトリに置く
2. リポジトリの「Settings」→「Pages」→ Source を「Deploy from a branch」、Branch を `main`、フォルダを `/ (root)` にして保存
3. 数分で `https://<GitHubのユーザー名>.github.io/<リポジトリ名>/` で開けるようになります

### 6. 公開先のドメインをFirebaseに許可する
1. Firebase の「Authentication」→「設定」→「承認済みドメイン」→「ドメインの追加」
2. `<GitHubのユーザー名>.github.io` を追加する（これを忘れるとログインでエラーになります）

## スマホで使う
- 公開したURLをスマホで開き、ホーム画面に追加するとアプリのように使えます
  - iPhone（Safari）：共有ボタン →「ホーム画面に追加」
  - Android（Chrome）：メニュー（︙）→「ホーム画面に追加」／「アプリをインストール」
- 一度読み込めば、電波のない場所でも記録でき、つながったときに自動で同期します

## 使っているもの
- 地図：Natural Earth（world-atlas、州・地域は Admin 1 – States, Provinces）、国土地理院 地球地図日本（jpn-atlas）
- 国名（日本語）：world-countries
- ログイン・保存：Firebase Authentication / Cloud Firestore（Firebase JS SDK 13.4.0）
