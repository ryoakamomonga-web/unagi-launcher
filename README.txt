うなぎ出荷アプリ ランチャーページ
=================================

ホーム画面のアイコンをうなぎにするための、小さな中継ページです。
開くと自動で出荷アプリに移ります。

■ 入っているファイル

  index.html     中継ページ本体
  icon-180.png   iPhone のホーム画面用アイコン
  icon-192.png   Android 用アイコン
  icon-512.png   Android 用アイコン（大）／画面に表示する絵
  manifest.json  Android 用の設定
  README.txt     このファイル

  ※ 4つのファイルは同じ階層に置いてください。フォルダを分けると
     アイコンが読み込まれません。

■ 置き場所（どれか1つ）

  A) Cloudflare Pages（おすすめ・ドラッグ&ドロップ）
     1. https://pages.cloudflare.com/ でアカウントを作る（無料）
     2. 「Create a project」→「Direct Upload」
     3. このフォルダごとドラッグ&ドロップ
     4. 発行された https://xxxx.pages.dev が公開URL

  B) GitHub Pages
     1. 新しいリポジトリを作る（Public）
     2. ファイル4つをそのままアップロード
     3. Settings → Pages → Source を main / (root) にする
     4. https://ユーザー名.github.io/リポジトリ名/ が公開URL

  C) Netlify
     https://app.netlify.com/drop にフォルダをドロップ

  いずれも無料枠で足ります。このページは誰が見ても
  「出荷アプリをひらく」ボタンが出るだけで、アプリ自体には
  Google ログインが必要なので、中身は見られません。

■ 使ってもらうときの説明

  1. 送られてきたURLをスマホで開く
  2. 「ホーム画面に追加したいので、ここで止める」を押す
  3. iPhone は下の共有ボタン、Android は右上の「︙」から
     「ホーム画面に追加」を押す
  4. 次からは、うなぎのアイコンを押すだけでアプリが開く

■ アプリのURLを変えたいとき

  index.html の中の
    <a class="go" id="go" href="https://script.google.com/...">
  の href を新しいURLに書き換えて、置き場所にアップロードし直して
  ください。

■ 補足

  ・このページ自体は Google ログイン不要です。ログインが要るのは
    移った先の出荷アプリのほうです。
  ・アイコンは icon-180.png などを差し替えれば変更できます。
    正方形の PNG にしてください。
