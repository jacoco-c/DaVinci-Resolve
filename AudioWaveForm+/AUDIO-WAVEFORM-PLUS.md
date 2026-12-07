# Audio Waveform+ 0.2.1 操作説明

## 更新

Update を押すと、新しい版があれば Fuse ファイルまで置き換わります。終わったら Resolve を終了して、もう一度開いてください。
ボタンがない 0.2.0 から移る最初の一度は、導入手順どおりにファイルをコピーします。

## 音声入力と同期

WAV fileを指定します。MediaInのAudioTrackでTimeline Audioを選択しても、このFuseへ音声は入りません。
日本語・絵文字を含むWindowsのパスは読み取り専用のUnicodeファイルI/Oで扱います。

- Use composition frame rate: 通常はオン。コンポジションのFPSに追従します。
- Frame rate: 上記をオフにしたときの手動FPSです。
- Audio start frame: WAV先頭を合わせるコンポジション内のフレーム。
- Audio offset: WAVの読み取り位置を秒単位でずらします。正の値は先の音を読みます。
- Channel: Mix / Left / Right。Mixは全チャンネルの算術平均で、逆相の音は打ち消し合います。

読み取り時刻は「(コンポジションのフレーム − Audio start frame) ÷ FPS ＋ Audio offset」です。
タイムライン全体のWAVを使い、FusionクリップがそのWAVの先頭から10秒後に始まる場合は、
Audio start frameをそのコンポジションの開始フレーム、Audio offsetを10にします。
タイムコードの時刻ではなく、WAV先頭からの経過時間を指定します。
WAVを同じ場所へ上書きしたら、AdvancedのReload audio / cache revisionの値を増やします。

## 表示の選択

StyleのDisplayでSpectrumまたはWaveformを選びます。
Saved appearance (compatibility)は以前保存した表示の互換用です。新しく設定する場合は前の2種類を使ってください。

| 設定 | 意味 |
|---|---|
| Spectrum | 周波数帯ごとの強さ。低音から高音を並べます |
| Waveform | 時間に沿った音声波形 |
| Draw style | Bars / needles、Line、Filled |
| Layout | Linear（直線）、Radial（円形） |
| Curve smoothing | 線・塗りつぶしの輪郭を滑らかにします |
| Spectrum bands | Spectrumの帯域数。最大128 |
| Waveform detail / points | Waveformの表示点数。最大1024 |
| Segmented bars | バーを区切るかどうか |
| Bar gap | バー間の隙間。0.99で最細 |
| Bar segments / Segment gap | 分割数と分割間の隙間 |
| Position Y / Center X | 基準位置。中央配置ならどちらも0.5 |
| Width / Height | 表示の幅と高さ |
| Circle radius | 円形の基準半径 |
| Line / peak thickness | 線とピークの太さ。最大30ピクセル |

### 波形の種類と片側表示

- Normal (signed): 正負を持つ音声波形。
- Bold (envelope): 各表示区間の最大振幅を輪郭として表示。
- Special (cubic envelope): 振幅を3乗し、小さい振幅を抑える輪郭。
- Positive (absolute): サンプルの絶対値を片側に表示。

Envelope sidesはBold / Specialのみに効きます。
Both sidesは両側、Positive / outward onlyは上側（円形なら外側）、
Negative / inward onlyは下側（円形なら内側）です。
Mirror spectrumはSpectrumを基準線の反対側にも表示する設定です。
Waveformの両側表示はEnvelope sidesで指定します。
dB scale for envelopeをオンにすると、Bold / Specialの高さをFloor / Ceilingに合わせて表示します。

Waveform time spanで表示する時間幅を指定します。
Playhead positionが0.5なら現在位置が中央、1なら右端です。

## ピークホールド

Show peak markersをオンにすると、Spectrumでは帯域ごと、Waveformでは各表示位置の振幅ピークを表示します。
Peak holdは保持する秒数、Peak fallは保持後に全高1相当を落ちる秒数です。
低いピークはその高さの割合だけ早く消えます。Bar fallはSpectrum本体の落下時間です。

| Peak marker line caps | 端部 |
|---|---|
| Round | 丸端 |
| Butt (flat) | 長さを延長しない平端 |
| Square (extended) | 線幅の半分ずつ延長する角端 |

**Bar gap = 0.99、Round、Line / peak thickness = 30** なら、ピークは直径30ピクセルの円になります。
密に並べると隣のピークと重なるため、必要なら帯域数・表示点数や太さも調整してください。
ColorのUse separate peak colorでピーク色を独立させられます。

## レベルと色

Gainは入力ゲイン（dB）、Floor / Ceilingは振幅を高さ0〜1へ割り当てる範囲です。
通常の符号付き波形やPositive波形は、dBレンジではなくGainを使います。
Color modeは高さグラデーション、dB zones、帯域ごとの色、単色から選べます。
dB zonesのMiddle starts atはHigh starts atより低い値にしてください。
Unlit segment opacityはSpectrumの消灯セグメントの不透明度です。

AdvancedのFFT sizeは1024〜8192。大きいほど低域を分離しやすくなり、時間方向の反応は鈍くなります。
Frequency spacingはLogarithmic / Linearです。
FFTはHann窓を使い、音量値は概算dBFSです。LUFSメーターではありません。

## すぐ試せる設定例

どの例も、まず透明BackgroundをCanvasへ接続し、Enable visualizationをオンにしてWAVを選びます。
ここでは既存ノードを置き換えるプリセットファイルではなく、現行UIで設定できる値を案内しています。

| 表示 | 主な設定 |
|---|---|
| デジタルバー | Display=Spectrum、Draw style=Bars、Layout=Linear、Segmented=オン |
| 連続バー | Spectrum、Bars、Linear、Segmented=オフ |
| 滑らかなスペクトラム | Spectrum、Line、Linear、Curve smoothing=1 |
| 中央の波形 | Waveform、Line、Linear、Waveform shape=Normal、Position Y=0.5 |
| 円形スペクトラム | Spectrum、Bars、Radial、Position Y=0.5、Height=0.48、Circle radius=0.18 |

塗りつぶしはDraw style=Filled、針状表示はBarsでSegmentedオフ・Bar gapを高くします。
Envelopeを片側だけ塗るなら、Waveform / Filled / Bold / Positive outward onlyを選びます。

## 外部レベル入力

SourceのExternal levelsは線形振幅の数値入力です。1が0 dBFS相当です。
SpectrumにはBand 01〜32を使い、外部入力時の帯域数は最大32です。
各入力に同じ広帯域レベルを入れても帯域別FFTにはなりません。
WaveformのBold / SpecialではBroadband levelの履歴を使えます。
符号付き波形やPositive波形にはPCMが必要なので、外部レベル入力には対応しません。
Fairlight Animatorなど上流Modifierの利用方法・可用性はホスト側に依存し、自動設定は行いません。

## 困ったとき

- 何も出ない: Canvas入力、透明Backgroundのサイズ、Enable、Source、WAV fileを確認してください。
- 動かない: ファイルの範囲外や無音でないか確認します。有効化を入れ直すかWAVを選び直してください。
  旧登録情報が残るセッションでは更新用の内部設定を自動復旧します。導入・更新後はResolveを再起動してください。
- 日本語パスで読めない: WAVの存在・形式・アクセス権を確認してください。Windowsでの日本語パス読み込みは検証済みです。
- 重い: 点数、帯域数、FFT size、線の太さ、波形の時間幅、ピーク保持時間を下げます。CPU描画です。
- 音が合わない: FPS、Audio start frame、Audio offsetを確認します。
- WAVを更新しても変わらない: Reload audio / cache revisionを増やします。
- Consoleにエラーが出る: エラー時は入力画像をそのまま返すため、透明Canvasでは何も出ないことがあります。

## 対応形式・制限・確認範囲

RIFF little-endian WAVのPCM 8/16/24/32bit、IEEE float32、一部WAVE_FORMAT_EXTENSIBLEに対応。
MP3、AAC、RF64、float64、圧縮WAVは未対応です。
波形の1回の読み取りは最大1,048,576サンプル。長い時間幅は短くしてください。
音声再生、Timeline AudioのPCM直接入力、GPU描画、Proxyの自動縮小は実装していません。
画像サイズ・DataWindowは入力Canvasに従います。正方形ピクセルでの利用を前提とします。

過去の実機確認: Windows / Resolve Studio 21.1.1でWAVのフレーム間変化、シーク、
日本語・絵文字パス、代表12スタイル、ピーク保持・消滅、更新用設定の削除後の再有効化を確認。
配布ZIPの本体とインストール済み本体のSHA-256一致を確認し、Resolve再起動後の新版登録・新規ノードでも確認しました。
日本語＋絵文字パスの検証用WAV、代表12種類のフレーム間変化、4種類の波形、片側表示、
ピーク保持と消滅、3種類の線端、直径30pxの円形ピークを実機で検査しました。
APIで全133入力を初期値へ戻し、WAVを再設定した後も更新が自動復旧することを確認しました。
画面上のリセットボタンを押す操作そのもの、クリーンな別PCへの導入、他ホストでの検証は未実施です。
Luaテスト・UnicodeファイルI/O・ZIP内容の検査も通過しています。
検証内容はCHANGELOG.mdも参照してください。
