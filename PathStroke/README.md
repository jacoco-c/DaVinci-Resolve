# Path Stroke 1.1.2 — Windows

パスに沿って、太さが変わる線を描く Fusion 用の Fuse です。
始点と終点に加え、途中の点を 0〜3 個まで選べます。細いところも透けず、線の太さだけが変わります。

![太さの見本](Preview.png)

## 対応環境

確認に使っている環境: Windows / DaVinci Resolve Studio 21.2。
Resolve の無料版、ほかのバージョン、Fusion Studio 単体、macOS、Linux は未確認です。
追加の Lua、Python、Reactor は不要です。

## インストール

1. ZIP を展開し、DaVinci Resolve を終了します。
2. エクスプローラーのアドレス欄に、次の場所を貼り付けて開きます。

   %APPDATA%\Blackmagic Design\DaVinci Resolve\Support\Fusion\Fuses

3. フォルダがなければ作成し、この配布物の PathStroke.fuse だけをコピーします。
   説明書や画像を Fuses フォルダへ入れる必要はありません。
   同じ名前のファイルがあるときは、必要なら自分で保管してから置き換えてください。
4. Resolve を起動します。Fusion ページで Shift+Space を押し、Path Stroke を追加します。
   表示言語が日本語のときは「線の塗り」という名前です。

## 最初の一本

1. ポリゴンマスクで線を描きます。Border Width を 0 より大きくします。この太さが 100% です。
   ポリゴン自体を画面に出す必要はありません。
2. ポリゴンのマスク出力を、Path Stroke の Path へつなぎます。
3. 反映（Apply）を押します。
4. Path Stroke の出力を Merge の前景へ、映像を Merge の背景へつなぎます。

ポリゴンの名前は Polygon1 のように、英数字とアンダースコアだけにしてください。

詳しい操作は [PATH-STROKE.md](PATH-STROKE.md) です。
上の見本は同じ計算で描いたもので、Fusion の画面写真ではありません。

## 更新・取り外し

ノードの「更新」を押すと、公開されている最新版を確認します。新しい版があれば、ダウンロードして PathStroke.fuse の置き換えまで行います。
置き換えたあとも、開いている Resolve には、終了してもう一度開くまで反映されません。
1.1.1 までにはこのボタンがありません。その版から移る最初の一度は、下のインストール手順でファイルをコピーします。
取得先は GitHub の公開リリースです。GitHub にログインしていなくても取得できます。

https://github.com/jacoco-c/DaVinci-Resolve/releases

取り外すときは Resolve を終了し、コピーした PathStroke.fuse を取り除きます。
その Fuse を使っているコンポジションでは、戻すまでノードを使えません。

## 同梱物

- PathStroke.fuse: 本体。この1ファイルで動作します。
- README.txt / README.md: 導入手順（同内容）。
- PATH-STROKE.md: 操作説明、制限、確認範囲。
- CHANGELOG.md: 更新内容。
- Preview.png: 太さの見本。
- LICENSE: MIT ライセンス。
- SHA256SUMS.txt: ファイル照合用の SHA-256 一覧。

## ライセンス

MIT。条件は同梱の [LICENSE](LICENSE) を参照してください。
Blackmagic Design の公式製品ではありません。
