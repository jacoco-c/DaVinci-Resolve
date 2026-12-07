# DaVinci Resolve tools

DaVinci Resolve / Fusion向けツールの公開リポジトリです。

配布物は、各リリースに添付した Windows ZIP です。GitHub が自動で作る Source code ZIP は使いません。
GitHub にログインしていなくても、公開中の ZIP を取得できます。

## Audio Waveform+

- [導入・使い方](AudioWaveForm%2B/README.md)
- [操作説明](AudioWaveForm%2B/AUDIO-WAVEFORM-PLUS.md)
- [更新履歴](AudioWaveForm%2B/CHANGELOG.md)
- [表示見本](AudioWaveForm%2B/Styles.png)
- [ライセンス（MIT）](AudioWaveForm%2B/LICENSE)
- [更新情報](AudioWaveForm%2B/update.json)

現行の配布物は AudioWaveformPlus-v0.2.1-Windows.zip です。
ノードの Update が、この更新情報を見て新しい版をダウンロードし、Fuse ファイルを置き換えます。
置き換えたあとは Resolve を終了して、もう一度開いてください。

## Path Stroke

- [導入・使い方](PathStroke/README.md)
- [操作説明](PathStroke/PATH-STROKE.md)
- [更新履歴](PathStroke/CHANGELOG.md)
- [太さの見本](PathStroke/Preview.png)
- [ライセンス（MIT）](PathStroke/LICENSE)
- [更新情報](PathStroke/update.json)

現行の配布物は PathStroke-v1.1.2-Windows.zip です。
ノードの「更新」が、この更新情報を見て新しい版をダウンロードし、Fuse ファイルを置き換えます。
置き換えたあとは Resolve を終了して、もう一度開いてください。

## 更新のしかた

update.json は channel=stable、update_enabled=true です。
Fuse は HTTPS でこのファイルと、そこに書かれた公式 ZIP だけを取得します。SHA-256 が一致したときだけ、Fuses フォルダの本体ファイルを置き換えます。
認証情報は Fuse にも配布物にも入れていません。
描画の途中では通信しません。ボタンを押したときだけ取得します。

リリースタグは製品名を含めます。
Audio Waveform+ の現行タグは audiowaveformplus-v0.2.1、Path Stroke の現行タグは pathstroke-v1.1.2 です。
