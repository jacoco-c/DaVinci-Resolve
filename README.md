# DaVinci Resolve tools

DaVinci Resolve / Fusion向けツールをまとめるリポジトリです。
現在は非公開で準備中です。

## Audio Waveform+

- [導入・使い方](AudioWaveForm%2B/README.md)
- [操作説明](AudioWaveForm%2B/AUDIO-WAVEFORM-PLUS.md)
- [更新履歴](AudioWaveForm%2B/CHANGELOG.md)
- [表示見本](AudioWaveForm%2B/Styles.png)
- [ライセンス（MIT）](AudioWaveForm%2B/LICENSE)
- [更新情報](AudioWaveForm%2B/update.json)

配布ZIPはReleasesの下書きへ添付しています。GitHubの自動生成Source code ZIPではなく、
AudioWaveformPlus-v0.2.0-Windows.zipを配布物として使います。

## 更新機能の準備状況

update.jsonは将来の更新チェック用の情報です。現在はupdate_enabled=false / channel=draftです。
0.2.0のFuseには更新チェック・インストールボタンを実装していません。
非公開リポジトリや下書きの配布物は、認証なしには取得できません。
利用者へGitHubトークンを配布したり、Fuseへ認証情報を埋め込んだりしない方針です。
公開範囲の変更・リリース公開は、所有者の指示を受けてから行います。

今後ほかのツールを追加しても混同しないよう、リリースタグは製品名を含めます。
Audio Waveform+の例: audiowaveformplus-v0.2.0。
