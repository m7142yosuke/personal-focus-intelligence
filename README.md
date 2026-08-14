# Personal Focus Intelligence — Public Site

Oura API の New Application 登録に必要な 3 つの URL（Website / Privacy Policy / Terms of Service）を
GitHub Pages で公開するための、最小構成の静的サイトです。

外部 CDN・Web フォント・JavaScript・analytics・cookie は一切使っていません。

## 公開 URL

```text
Website:
https://m7142yosuke.github.io/personal-focus-intelligence/

Privacy Policy:
https://m7142yosuke.github.io/personal-focus-intelligence/privacy/

Terms of Service:
https://m7142yosuke.github.io/personal-focus-intelligence/terms/
```

## ファイル構成

```text
.
├── index.html          # Website
├── privacy/index.html  # Privacy Policy
├── terms/index.html    # Terms of Service
├── style.css           # 共通CSS（最小限・レスポンシブ・ダークモード対応）
├── .nojekyll           # GitHub Pages の Jekyll 処理を無効化
└── README.md
```

## GitHub Pages の有効化手順

1. GitHub でこのリポジトリを開く
2. 上部タブの **Settings** をクリック
3. 左サイドバーの **Pages** をクリック
4. **Build and deployment** の **Source** で **Deploy from a branch** を選択
5. **Branch** で `main`、フォルダは `/ (root)` を選択し **Save**
6. 数十秒〜数分後、Settings → Pages の上部に "Your site is live at ..." と公開 URL が表示される

ビルドの進捗はリポジトリの **Actions** タブで確認できます。

## Oura の New Application に設定する

[Oura Cloud の Developer ページ](https://cloud.ouraring.com/oauth/applications) で
New Application を作成し、上記「公開 URL」の 3 つをそれぞれ Website / Privacy Policy /
Terms of Service に設定します。末尾のスラッシュを含めた形で登録するのが確実です。

## ローカルでの確認

```bash
python3 -m http.server 4173
```

http://localhost:4173/ を開くと、`/privacy/` `/terms/` も含めて公開時と同じ形で確認できます。

## メモ

- Privacy Policy / Terms of Service の「Last updated」は `2026-08-14` です。内容を変更した際は更新してください。
- Contact はメールアドレスではなく、このリポジトリの GitHub Issues へのリンクにしています。
- **このリポジトリは Public です。** Oura の client ID / client secret / access token / refresh token を
  絶対にここへ置かないでください。
