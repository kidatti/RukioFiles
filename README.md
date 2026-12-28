# RukioFiles

Rukio Files は、フォルダを2つ並べて整理できる Mac 用のファイラーです。画像を大きく表示しながら、数字キーでフォルダへ振り分けられます。このリポジトリはバイナリ配布専用で、アプリのソースコードは含みません。

## ダウンロード

現在の配布版は **v0.1.0 / Build 1** です。

- [ダウンロード（ZIP）](https://github.com/kidatti/RukioFiles/releases/download/v0.1.0/Rukio-Files-0.1.0-build1-arm64.zip)
- [チェックサム（SHA-256）](https://github.com/kidatti/RukioFiles/releases/download/v0.1.0/Rukio-Files-0.1.0-build1-arm64.zip.sha256)
- [更新履歴](CHANGELOG.md)
- [すべてのリリース](https://github.com/kidatti/RukioFiles/releases)

| 項目 | 動作環境 |
| --- | --- |
| OS | macOS 15 以降 |
| 対応機種 | Apple Silicon（M1以降）搭載 Mac。Intel 搭載 Mac には対応していません |

Developer ID で署名し、Apple の公証を受けています。

## インストール

1. ZIP を展開し、`Rukio Files.app` を「アプリケーション」フォルダへ移動します。
2. アプリを起動します。デスクトップや書類などを初めて開くとき、macOS がアクセスの許可を求めます。
3. 許可しなかったフォルダは、システム設定の「プライバシーとセキュリティ」で後から許可できます。

更新するときは、アプリを終了してから、新しい ZIP のアプリで置き換えてください。自動更新機能はありません。メニュー「Rukio Files > 最新版のページを開く」で、最新版を確認できます。

## 主な機能

- 2つのペインとタブ。終了時の状態を次回起動時に復元
- コピー、移動、名前変更、ゴミ箱。同名の確認、進捗表示、中止、元に戻す（`⌘Z`）
- 画像整理: サムネイル表示、大きな表示と前後の送り、`1`〜`9` キーでのフォルダへの振り分け
- 一括リネーム: 文字の置き換え、連番、日付（写真は撮影日時）
- 名前とタグでの検索、中身が同じ画像の検出
- Finder のタグ、ZIP の圧縮と展開（パスワード付き ZIP には非対応）
- よく使うフォルダをサイドバーに登録

削除は必ずゴミ箱へ移します。ファイルや利用状況を外部へ送信しません。

## チェックサムの確認

ZIP と `.sha256` を同じ場所に保存して実行します。

```sh
shasum -a 256 -c Rukio-Files-0.1.0-build1-arm64.zip.sha256
```

GitHub が自動表示する「Source code」は配布案内のアーカイブであり、アプリのソースコードは含みません。

## 不具合・お問い合わせ

不具合の報告やご要望は [Issues](https://github.com/kidatti/RukioFiles/issues) にお寄せください。
利用バージョン、macOS のバージョン、再現手順を記載し、個人情報や公開できない画像は添付しないでください。
