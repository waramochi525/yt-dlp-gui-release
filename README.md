<div align="center">
  <img src="assets/icon.png" alt="yt-dlp GUI Icon" width="84" />
  <h1>yt-dlp GUI Downloader</h1>
  <p>
    <strong>シンプル・安全・高機能な <code>yt-dlp</code> Windows デスクトップ GUI</strong>
  </p>
  <p>
    <img src="https://img.shields.io/badge/Version-1.0.0-0ea5e9" alt="Version" />
    <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20(64bit)-lightgrey" alt="Platform" />
    <img src="https://img.shields.io/badge/License-MIT-green" alt="License" />
  </p>
  <p>
    <h3>
      <a href="https://github.com/waramochi525/yt-dlp-gui-release/releases/download/v1.0.0/yt-dlp-gui.exe">
        ⬇ ダウンロード (yt-dlp-gui.exe v1.0.0)
      </a>
    </h3>
  </p>
</div>

---

## 🌟 主な機能

- **事前プレビュー**: ダウンロード前に動画のタイトル・投稿者・再生時間・サムネイル・`LIVE` 状態を確認できます。
- **キュー ＆ クリップボード監視**: 複数の URL をまとめて連続ダウンロード。クリップボード監視で URL コピーだけで自動追加も可能。
- **区間指定（切り抜き）**: 開始時間〜終了時間を指定して欲しいシーンだけ保存できます（※`ffmpeg` 必須）。
- **多彩な保存形式**: 最高画質 (MP4 / オリジナル形式)、1080p、720p、480p、音声のみ (MP3 / M4A)。
- **禁止文字の半角置換**: `/` や `:` などを全角にせず、`-` / `_` / スペース等に置換する設定を選べます。
- **ジャケット画像・字幕保存**: MP3 / M4A / MP4 へのサムネイル・メタデータ埋め込み、字幕（`.srt`）の同時保存に対応。
- **Cookie 連携 ＆ 自動診断**: `cookies.txt` 指定時に YouTube のログイン Cookie 有無を自動チェックします。
- **履歴検索 ＆ テーマ・フォント切替**: ダーク / ライト切替、フォント（`BIZ UDPゴシック` 等）と文字サイズをリアルタイム変更可能。

---

## 🚀 使い方

1. 上の **「ダウンロード (yt-dlp-gui.exe v1.0.0)」** または右側の **[Releases](../../releases)** から `yt-dlp-gui.exe` をダウンロードします。
2. `yt-dlp-gui.exe` をダブルクリックして起動します（Python のインストールは不要です）。
3. 高画質結合（1080p以上）や MP3 抽出・切り抜きを使う場合は、起動後にアプリ右上の **「ffmpeg: 未導入」** ボタンからワンクリックで `ffmpeg` を導入できます。

> [!NOTE]
> **Windows のセキュリティ警告が出た場合**
> - **SmartScreen（「Windows によって PC が保護されました」）**: 「詳細情報」→「実行」から起動できます。
> - **スマート アプリ コントロールが厳格（ON）な環境**: OS 仕様により署名のない実行ファイルがブロックされる場合があります。

---

## ❓ YouTube で「Sign in to confirm you're not a bot」エラーが出たら

1. Chrome 等に拡張機能 **「Get cookies.txt LOCALLY」** を入れます。
2. YouTube (`https://www.youtube.com/`) を開き、右上に自分のアイコンが表示されている（ログイン済み）状態にします。
3. そのタブ上で **Export** を押して `cookies.txt` を保存します。
4. アプリの **設定 → Cookie 連携 → cookies.txt** で保存したファイルを選択し、**「✓ YouTube のログイン Cookie を検出しました」** と表示されたら再実行してください。

---

## ⚠️ 免責事項

ダウンロードしたコンテンツの著作権および各動画配信サービス・プラットフォームの利用規約を遵守し、私的利用の範囲内で自己責任のもとご使用ください。