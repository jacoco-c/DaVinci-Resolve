# Audio Waveform+ 0.2.1 — Windows

WAV音声から、音に合わせて動くスペクトラムや波形を作るFusion用Fuseです。
バー・線・塗りつぶし、直線・円形を組み合わせられます。

## 対応環境

確認済み: Windows / DaVinci Resolve Studio 21.1.1。
Resolve無料版、ほかのバージョン、Fusion Studio単体、macOS、Linuxは未確認です。
外部のLua・Python・Reactorのインストールは不要です。
Timeline Audioの直接入力には対応していません。WAVファイルを選択して使います。

## インストール

1. ZIPを展開し、DaVinci Resolveを終了します。
2. Windowsのエクスプローラーのアドレス欄へ、次の場所を貼り付けて開きます。

   %APPDATA%\Blackmagic Design\DaVinci Resolve\Support\Fusion\Fuses

3. フォルダがなければ作成し、この配布物のAudioWaveformPlus.fuseをコピーします。
   説明書や画像をFusesへ入れる必要はありません。
   同名ファイルがある場合は、必要に応じてご自身で保管してから置き換えてください。
4. Resolveを起動します。FusionページでShift+Spaceを押し、Audio Waveform+を追加します。

## 最初の表示

透明なBackgroundを用意し、Audio Waveform+のCanvasへつなぎます。
BackgroundのAlphaを0にしてください。画像サイズはBackground側で指定します。

```text
透明Background → Audio Waveform+ → MergeのForeground（緑入力）
映像 ─────────────────────────→ MergeのBackground（黄入力）
                                  Merge → MediaOut
```

1. Enable visualizationをオンにします。
2. SourceをWAV fileにして、WAV fileから音声を選びます。日本語フォルダにも対応しています。
3. StyleのDisplayをSpectrumまたはWaveformにします。
4. 再生するか、フレームを移動します。

まず試すだけならSourceのDemoでも動きます。Demoは合成データで、音声解析ではありません。
Audio Waveform+自体は音声を再生しません。

## 操作説明と設定例

詳しい説明と5種類の設定例は [AUDIO-WAVEFORM-PLUS.md](AUDIO-WAVEFORM-PLUS.md) を参照してください。
表示一覧は [Styles.png](Styles.png) です。これは自作デモデータを同じ描画コードで描いた見本で、
Fusion画面のスクリーンショットではありません。

## 更新・取り外し

ノードの Update を押すと、公開されている最新版を確認します。新しい版があれば、ダウンロードして AudioWaveformPlus.fuse の置き換えまで行います。
置き換えたあとも、開いている Resolve には、終了してもう一度開くまで反映されません。
0.2.0 にはこのボタンがありません。その版から移る最初の一度は、下のインストール手順でファイルをコピーします。
取得先は GitHub の公開リリースです。GitHub にログインしていなくても取得できます。

https://github.com/jacoco-c/DaVinci-Resolve/releases

取り外す場合は Resolve を終了し、コピーした AudioWaveformPlus.fuse を取り除きます。
その Fuse を使う既存コンポジションでは、再インストールするまでノードを利用できなくなります。

## 同梱物

- AudioWaveformPlus.fuse: 本体。描画・音声解析コードを含む単体ファイル。
- README.txt / README.md: 導入手順（同内容）。
- AUDIO-WAVEFORM-PLUS.md: 操作説明・設定例・制限・確認範囲。
- CHANGELOG.md: 更新内容。
- Styles.png: 表示見本。
- LICENSE: MITライセンス。
- SHA256SUMS.txt: ファイル照合用のSHA-256一覧。

## ライセンス

MIT。条件は同梱LICENSEを参照してください。
Blackmagic Designの公式製品ではありません。既存のAudioWaveform等のコード・素材・音源は同梱していません。
