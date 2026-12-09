# 複数端末同期（Firebase）＆スマホアプリ化（PWA）セットアップガイド

このアプリは初期状態ではブラウザの `localStorage` にデータを保存しますが、**Firebase（無料プラン）** を設定して Web に公開すると、**iPhone / Android / PC の間で勤務データ・設定・控除額をリアルタイムに自動同期**できます。

---

## 1. Firebase プロジェクトの作成（無料 Spark プラン）

1. [Firebase Console](https://console.firebase.google.com/) に Google アカウントでログインし、**「プロジェクトを追加」** をクリックします。
2. プロジェクト名（例: `my-payroll-app`）を入力し、作成します（Google アナリティクスはオフでも構いません）。

## 2. ログイン機能（Authentication）の有効化

1. 左メニューの **「構築」→「Authentication」** を開き、**「始める」** をクリックします。
2. **「Sign-in method」** タブから以下を有効にします：
   - **Google**（ワンクリックでログインしたい場合）
   - **メール / パスワード**（メールアドレスで登録したい場合）
3. 公開予定のドメイン（例: `<ユーザー名>.github.io` や `*.pages.dev`）を **「Authentication」→「Settings」→「承認済みドメイン」** に追加します（Firebase Hosting の場合は自動追加されます）。

## 3. データベース（Firestore）の作成とセキュリティルール

1. 左メニューの **「構築」→「Firestore Database」** を開き、**「データベースの作成」** をクリックします。
2. ロケーションは `asia-northeast1`（東京）などを選び、開始モードを選んで作成します。
3. **「ルール」** タブを開き、本人のデータのみ読み書きできるよう以下のルールを設定して **「公開」** します：

```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

## 4. `firebase-config.js` に設定値を貼り付け

1. Firebase Console の歯車アイコン **「プロジェクトの設定」→「全般」** を開きます。
2. 下部の **「マイアプリ」→「</>（ウェブアプリ）」** をクリックし、アプリを登録します。
3. 表示された `firebaseConfig` の値を、同じフォルダー内の `firebase-config.js` にそのまま貼り付けます：

```js
window.FIREBASE_CONFIG = {
  apiKey: "AIzaSy...",
  authDomain: "your-project.firebaseapp.com",
  projectId: "your-project",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "1234567890",
  appId: "1:1234567890:web:abcdef"
};
```

> **補足**: `apiKey` や `projectId` などのウェブアプリ設定は公開サイトに含まれても問題ない設計です。データの保護は上の Firestore セキュリティルールで行われます。

## 5. 無料ホスティングで公開する（GitHub Pages / Cloudflare Pages）

このフォルダー内の全ファイル（`index.html`, `firebase-config.js`, `tax-table-2026.js`, `manifest.json`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png`）をそのまま公開します。

- **GitHub Pages の場合**
  1. GitHub でリポジトリを作成（Private でも、GitHub Pages は無料プランだと Public 公開が必要）し、フォルダーの中身をアップロードします。
  2. リポジトリの **Settings → Pages → Build and deployment** で `main` ブランチを選択して保存します。
  3. 数分後に `https://<ユーザー名>.github.io/<リポジトリ名>/` でアクセスできるようになります。
- **Cloudflare Pages の場合**
  1. [Cloudflare Dashboard](https://dash.cloudflare.com/) → **Workers & Pages → Create** で、フォルダーを直接アップロードするか GitHub リポジトリを連携します。
  2. `https://<プロジェクト名>.pages.dev` で即時公開されます（リポジトリを非公開のまま公開したい場合にも便利です）。

## 6. スマホでホーム画面に追加（アプリ化）

公開 URL をスマホで開き、以下の手順でホーム画面に追加すると、アドレスバーなしの全画面アプリとして起動できます：

- **iPhone（Safari）**: 画面下部の **共有ボタン（□↑）** → **「ホーム画面に追加」** → **「追加」**
- **Android（Chrome）**: 右上の **メニュー（⋮）** → **「ホーム画面に追加」** または **「アプリをインストール」**

ログインすると、この端末にすでに入力済みのローカルデータがある場合は自動でクラウドへ移行されます。
