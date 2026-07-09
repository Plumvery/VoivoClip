# <img src="image/application.ico" width="48"> VoivoClip

[![GitHub tag](https://img.shields.io/github/v/tag/Plumvery/VoivoClip?color=blue)](https://github.com/Plumvery/VoivoClip/tags)
[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Copyright (c) 2023-2026 led-mirage

VoivoClip は、クリップボードにコピーされたテキストを監視し、読み上げエンジンで再生する Windows 向けアプリです。

このリポジトリは [led-mirage/VoivoClip](https://github.com/led-mirage/VoivoClip) をベースに、既定の読み上げエンジンを [AivisSpeech](https://aivis-project.com/) に向けたフォークです。AivisSpeech は VOICEVOX 互換の HTTP API を実装しているため、アプリ内部の基本的な呼び出し方法は VOICEVOX と同じです。

## このフォークの既定値

`settings.json` とソースコードの既定値は、AivisSpeech 向けに変更済みです。

| 設定 | 既定値 | 説明 |
| --- | --- | --- |
| `voicevox_server` | `http://127.0.0.1:10101` | AivisSpeech のローカル API。VOICEVOX の既定ポートは `50021` です。 |
| `voicevox_install_path` | `%LOCALAPPDATA%/Programs/AivisSpeech/AivisSpeech.exe` | AivisSpeech を自動起動するための実行ファイルパスです。 |
| `speaker_id` | `888753760` | AivisSpeech のスタイル ID です。声はアプリのドロップダウンから選択して保存できます。 |
| `speed_scale` | `1.2` | 読み上げ速度です。GUI から変更できます。 |
| `pitch_scale` | `0.0` | 声の高さです。必要に応じて `settings.json` を編集してください。 |
| `replacements` | `[]` | 読み上げ前に適用する正規表現ベースの置換設定です。 |

VOICEVOX で使いたい場合は、`voicevox_server` を `http://127.0.0.1:50021` に、`voicevox_install_path` を VOICEVOX.exe のパスに変更してください。

## 機能

- クリップボード監視の開始と停止
- 話者・スタイルの選択
- 話速調整（0.5 - 2.0）
- 直前の読み上げテキストの再読み上げ
- 設定値の自動保存
- 正規表現による読み上げテキストの置換
- AivisSpeech / VOICEVOX 互換 API への接続

## スクリーンショット

<img width="189" alt="screenshot" src="https://github.com/led-mirage/VoivoClip/assets/139528700/3e06d108-3f5f-4c41-bcee-ad7fe6171a0e">

https://github.com/led-mirage/VoivoClip/assets/139528700/24307f87-4b5b-4f0c-837a-66c164acba4e

## 動作環境

- Windows
- Python 3.12 系
- AivisSpeech（既定接続先: `http://127.0.0.1:10101`）
- VOICEVOX 互換 API を持つエンジン

オリジナル版では VOICEVOX 0.14.10 - 0.19.2、VOICEVOX ENGINE 0.14.6 - 0.16.1 で動作確認されています。

## Python で実行する

### 1. AivisSpeech を起動する

AivisSpeech をインストールして起動してください。既定の接続先は `http://127.0.0.1:10101` です。

アプリ起動時に AivisSpeech が見つからない場合は、`voicevox_install_path` の実行ファイルを自動起動しようとします。

### 2. ソースコードを取得する

```bash
git clone https://github.com/Plumvery/VoivoClip.git
cd VoivoClip
```

### 3. ライブラリをインストールする

```bash
pip install -r requirements.txt
```

現在の実行時依存関係は次の通りです。

- `pillow==12.1.1`
- `PyAudio==0.2.14`
- `pyperclip==1.8.2`
- `requests==2.32.4`

### 4. アプリを起動する

```bash
python application.py
```

設定ファイルを切り替えたい場合は `--setting` を指定します。

```bash
python application.py --setting my_settings.json
```

## EXE を使う・作成する

このフォークの配布バイナリは、[Releases](https://github.com/Plumvery/VoivoClip/releases) に公開されたものを使用してください。Release が無い場合、またはローカル環境で内容を確認して使いたい場合は、Python で実行するか、次の手順でビルドしてください。

```bash
pip install pyinstaller==6.16.0
build.bat
buildnc.bat
```

- `VoivoClip.exe`: コンソールも起動する版
- `VoivoClipNC.exe`: コンソールなしで起動する版

PyInstaller で作成した EXE は、ウィルス対策ソフトに誤検知される場合があります。気になる場合は Python で実行してください。

参考として、オリジナル版 v0.3.5 の VirusTotal 結果は次の通りです。

- VoivoClip.exe: [72 個中 2 個のアンチウィルスエンジンで検出](https://www.virustotal.com/gui/file/2397efdf492fed0e0b955b7fb05ca4ddc1e84f5b77648e08049228b7203e54cc/detection)
- VoivoClipNC.exe: [71 個中 4 個のアンチウィルスエンジンで検出](https://www.virustotal.com/gui/file/0d7acf01fb30e11ee06702f37194dff26707aa23d1e687a6ab665abac89abd62/detection)

<img src="doc/virustotal_0.3.5.png" width="600">

## 設定

`settings.json` にはアプリの設定が保存されます。GUI で変更した話者と話速は自動保存されます。

`replacements` には、読み上げ前に適用する置換ルールを設定できます。置換対象の `pattern` は正規表現、置換後の `replacement` は通常の文字列です。

括弧内のテキストと URL を除去して読み上げたい場合の例:

```json
{
    "replacements": [
        {
            "pattern": "\\(.*?\\)|（.*?）",
            "replacement": ""
        },
        {
            "pattern": "https?:\\/\\/(?:[\\w\\-\\.]+)+(?:[\\w\\.\\/\\?%&=]*)?",
            "replacement": ""
        }
    ]
}
```

## メディア掲載

### [@IT: 「ずんだもん校正術」と「自分で実装する浮動小数点数値の加算」](https://atmarkit.itmedia.co.jp/ait/articles/2507/28/news016.html)

オリジナルの VOICEVOX 連携版が、校正作業用・無料音声読み上げツールとして紹介されました（2025年7月28日）。

## 使用している主なライブラリ

### requests 2.32.4

ホームページ: https://requests.readthedocs.io/en/latest/
ライセンス: [Apache License 2.0](https://github.com/psf/requests/blob/main/LICENSE)

### pyperclip 1.8.2

ホームページ: https://github.com/asweigart/pyperclip/tree/master
ライセンス: [BSD 3-Clause "New" or "Revised" License](https://github.com/asweigart/pyperclip/blob/master/LICENSE.txt)

### PyAudio 0.2.14

ホームページ: https://people.csail.mit.edu/hubert/pyaudio/
ライセンス: [MIT License](https://people.csail.mit.edu/hubert/pyaudio/)

### Pillow 12.1.1

ホームページ: https://python-pillow.org/
ライセンス: [HPND License](https://raw.githubusercontent.com/python-pillow/Pillow/main/LICENSE)

### PyInstaller 6.16.0

ホームページ: https://github.com/pyinstaller/pyinstaller
ライセンス: GPL 2.0 License / Apache License 2.0

## ライセンス

本アプリケーションは [MIT ライセンス](https://opensource.org/licenses/MIT) の下で公開されています。詳細は [LICENSE](LICENSE) を参照してください。

## バージョン履歴

### Unreleased

- 既定の接続先と自動起動パスを AivisSpeech 向けに変更
- 既定の `speaker_id` を AivisSpeech のスタイル ID に変更
- `/synthesis` 呼び出しを JSON リクエストとして送信するよう変更

### 0.3.5 (2026/02/13)

- Pillow を 12.1.1 に更新（CVE-2026-25990 対応）
- PyInstaller を 6.16.0 に更新

### 0.3.4 (2025/06/15)

- requests を 2.32.4 に更新（CVE-2024-47081 対応）
- PyInstaller を 6.14.0 に更新

### 0.3.3 (2024/06/15)

- プログラム引数で設定ファイル名を渡せるように変更
- requests を 2.32.3 に更新
- pillow を 10.3.0 に更新
- PyInstaller を 6.7.0 に更新

### 0.3.2 (2024/06/08)

- 再生環境による文末の音声途切れ問題を軽減するため、再生終了後に 0.2 秒間の待機時間を追加

### 0.3.1 (2024/06/01)

- issue #3 に対応（正規表現で置換する位置を変更）

### 0.3.0 (2024/04/13)

- 置換文字列を設定できるように変更（正規表現で指定）

### 0.2.2 (2024/02/04)

- ローカル PC で PyInstaller を使用してビルドするよう変更（誤検知対策）
- Pillow を 10.2.0 に更新
- VOICEVOX 0.16.1 で動作確認

### 0.2.1 (2024/01/14)

- メソッド名修正（動作に影響なし）

### 0.2.0 (2024/01/06)

- 起動時に自動的に VOICEVOX の起動を試みるように変更
- 起動時のウィンドウの位置を右下に変更
- アプリケーションアイコンを追加
- その他、微修正

### 0.1.0 (2023/11/24)

- ファーストリリース
