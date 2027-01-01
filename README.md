<div align="center">
  <img src="assets/icon.png" alt="yt-dlp GUI Icon" width="84" />
  <h1>yt-dlp GUI Downloader</h1>
  <p>
    <strong>シンプル・安全・高機能な <code>yt-dlp</code> デスクトップ GUI（Windows / macOS 対応）</strong>
  </p>
  <p>
    <img src="https://img.shields.io/badge/Version-1.2.0-0ea5e9" alt="Version" />
    <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20%7C%20macOS%20(Apple%20Silicon%20%2F%20Intel)-lightgrey" alt="Platform" />
    <img src="https://img.shields.io/badge/License-MIT-green" alt="License" />
  </p>
  <p>
    <h3>
      <a href="https://github.com/waramochi525/yt-dlp-gui-release/releases/download/v1.2.0/yt-dlp-gui.exe">
        ⬇ Windows 版ダウンロード (yt-dlp-gui.exe v1.2.0)
      </a>
    </h3>
    <h3>
      <a href="https://github.com/waramochi525/yt-dlp-gui-release/releases/download/v1.2.0/yt-dlp-gui-macos-arm64.dmg">
        ⬇ macOS 版ダウンロード [Apple Silicon: M1以降] (.dmg v1.2.0)
      </a>
    </h3>
    <h3>
      <a href="https://github.com/waramochi525/yt-dlp-gui-release/releases/download/v1.2.0/yt-dlp-gui-macos-intel.dmg">
        ⬇ macOS 版ダウンロード [Intel Mac] (.dmg v1.2.0)
      </a>
    </h3>
  </p>
</div>

---

## 主な機能

- **事前プレビュー**: ダウンロード前に動画のタイトル・投稿者・再生時間・サムネイル・`LIVE` 状態を確認できます。
- **並列ダウンロード ＆ キュー**: 推奨の **2 / 3 / 4 本** を選択式（5本以上はカスタム数値入力で最大 16 本）で指定でき、複数動画の同時並列ダウンロードや行ごとの進捗・個別停止に対応。HLS 分割通信の同時フラグメント設定やクリップボード監視自動追加も可能。
- **区間指定（切り抜き）**: 開始時間〜終了時間を指定して欲しいシーンだけ保存できます（※`ffmpeg` 必須）。
- **多彩な保存形式**: 最高画質 (MP4 / オリジナル形式)、1080p、720p、480p、音声のみ (MP3 / M4A)。
- **禁止文字の半角置換**: `/` や `:` などを全角にせず、`-` / `_` / スペース等に置換する設定を選べます。
- **ジャケット画像・字幕保存**: MP3 / M4A / MP4 へのサムネイル・メタデータ埋め込み、字幕（`.srt`）の同時保存に対応。
- **Cookie 連携 ＆ 自動診断**: `cookies.txt` 指定時に YouTube のログイン Cookie 有無を自動チェックします。
- **履歴検索 ＆ テーマ・フォント切替**: ダーク / ライト切替、フォント（`BIZ UDPゴシック` / `Hiragino Sans` 等）と文字サイズをリアルタイム変更可能。
- **アプリ内自己更新**: 新バージョンの確認〜更新〜再起動、および `yt-dlp`・`ffmpeg` の導入・更新をすべてアプリ内で完結できます。

---

## 使い方（Windows）

1. 上の **「Windows 版ダウンロード (yt-dlp-gui.exe v1.2.0)」** または右側の **[Releases](../../releases)** から `yt-dlp-gui.exe` をダウンロードします。
2. `yt-dlp-gui.exe` をダブルクリックして起動します（Python のインストールは不要です）。
3. 高画質結合（1080p以上）や MP3 抽出・切り抜きを使う場合は、起動後にアプリ右上の **「ffmpeg: 未導入」** ボタンからワンクリックで `ffmpeg` を導入できます。

> [!NOTE]
> **Windows のセキュリティ警告が出た場合**
> - **SmartScreen（「Windows によって PC が保護されました」）**: 「詳細情報」→「実行」から起動できます。
> - **スマート アプリ コントロールが厳格（ON）な環境**: OS 仕様により署名のない実行ファイルがブロックされる場合があります。

---

## 使い方（macOS：Apple Silicon / Intel Mac 両対応）

1. お使いの Mac に合わせて上から `.dmg` をダウンロードします（左上の  メニュー →「このMacについて」で Apple M1/M2/M3/M4 等なら **Apple Silicon 版**、Intel プロセッサなら **Intel 版** を選択）。
2. ダウンロードした `.dmg` をダブルクリックで開き、中の `yt-dlp-gui.app` を横の **Applications** フォルダへドラッグ＆ドロップします（Python のインストールは不要です）。
3. **ffmpeg の導入（高画質結合・MP3 抽出・切り抜き用）**: アプリ起動後、右上の **「ffmpeg: 未導入」** ボタンからワンクリックで自動導入できます（Homebrew や Xcode は不要です）。
4. **Deno の導入（JS ランタイム・推奨）**: YouTube の最新フォーマット取得を安定させるため、ターミナルで以下を実行しておくと自動で認識されます（Intel Mac / Apple Silicon 両対応）。
   ```bash
   curl -fsSL https://deno.land/install.sh | sh -s -- -y
   ```

> [!NOTE]
> **初回起動時に「開発元を検証できないため開けません」と表示された場合**
> - `yt-dlp-gui.app` を **Control キーを押しながらクリック（右クリック）→「開く」** で開けます。
> - macOS Sequoia / Tahoe 以降で上記が出ない場合は、一度開いたあとに **システム設定 → プライバシーとセキュリティ →「このまま開く」** を押すか、ターミナルで以下を実行してください:
>   ```bash
>   xattr -cr /Applications/yt-dlp-gui.app
>   ```
> - 設定ファイル（`settings.json` / `history.json`）や自動導入された `ffmpeg` は `~/Library/Application Support/yt-dlp-gui` に安全に保存されます。

---

## YouTube で「Sign in to confirm you're not a bot」エラーが出たら

1. Chrome 等に拡張機能 **「Get cookies.txt LOCALLY」** を入れます。
2. YouTube (`https://www.youtube.com/`) を開き、右上に自分のアイコンが表示されている（ログイン済み）状態にします。
3. そのタブ上で **Export** を押して `cookies.txt` を保存します。
4. アプリの **設定 → Cookie 連携 → cookies.txt** で保存したファイルを選択し、**「✓ YouTube のログイン Cookie を検出しました」** と表示されたら再実行してください。

---

## 免責事項

ダウンロードしたコンテンツの著作権および各動画配信サービス・プラットフォームの利用規約を遵守し、私的利用の範囲内で自己責任のもとご使用ください。
