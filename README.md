# NamaMidiMap（なまみま）

MIDIキーボードの入力を、キーごとに設定した音色・音程へ変換して鳴らすアプリです。PWA試作版（単一ファイル）。

- 本体は `index.html` の1ファイルです
- Playストアでは配布しません

## リンク
- アプリ本体: https://nama1223.com/NamaMidiMap/
- Nama Studio トップ: https://nama1223.com/

## できること

- USB／BluetoothのMIDIキーボードから入力（Web MIDI対応ブラウザが必要）
- キーの範囲ごとに音色と移調を設定（範囲が重なったら上の設定が優先）
- ティンパニの実音源（ヒット／ロール）を標準搭載。音色はベロシティで切り替わります
- 基準ピッチ A=415〜466Hz（0.5Hz刻み）と、セント単位の微調整
- 設定セットの保存・ワンタップ切替、JSONでの書き出し／読み込み（端末間の共有用）
- スリープ防止（Wake Lock）

## 注意

- ファイルを直接開いた環境（content:// など）では、Web MIDIとスリープ防止がブラウザに許可されません。上のアプリ本体リンク（HTTPS）から開いてください
- Bluetoothスピーカーは遅延が大きいため、演奏用途には向きません

## ティンパニ音源について

- `samples/timpani/` の音源は VSCO 2 Community Edition（Versilian Studios）のティンパニを、モノラル化・音量補正・ループ加工して Ogg Opus 化したものです。ライセンスは CC0 1.0（パブリックドメイン相当）です
- 対応表は `samples/timpani/manifest.json`（音名・音域・ベロシティ層とファイルの対応）
