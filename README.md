# IFCビューア v2

ブラウザで動くIFCビューアです（PC・iPad対応）。インストールは要りません。

## 使い方
1. 「IFCを開く」でファイルを選ぶか、画面にドロップします。
2. 操作方法
   - マウス：左ドラッグで回転、右ドラッグで移動、ホイールで拡大
   - iPad：1本指で回転、2本指で拡大・移動、タップで部材を選択
3. 左の「種別」で部材の表示を切り替えます。右の「情報」にプロパティが出ます。

※IFCファイルは端末の中だけで処理します。サーバーには送信しません。

## GitHub Pagesで公開する手順
1. GitHubで新しいリポジトリを作り、このフォルダの中身（index.html、web-ifc.wasm、.nojekyll、README.md）をアップロードします。
2. Settings → Pages → Branch を `main` / `/(root)` にして保存します。
3. 数分後、`https://<ユーザー名>.github.io/<リポジトリ名>/` で開けます。

※index.htmlを直接ダブルクリックしても動きません（wasmの読み込みでブラウザに止められます）。GitHub Pagesなど、Webサーバー経由で開いてください。

## 使用ライブラリ
- [web-ifc](https://github.com/ThatOpen/engine_web-ifc) 0.0.81（MPL-2.0）：web-ifc.wasmを同梱
- [three.js](https://threejs.org/) 0.170.0（MIT）：CDNから読み込み
