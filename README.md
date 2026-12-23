# paseo-test-repo3

Paseo で Git worktree を作成し、セットアップと変更の検査が正しく動くことを確認するためのリポジトリです。

## 起動方法

Git と POSIX 互換の sh を用意し、Paseo で新しい作業ツリーを作成します。
[paseo.json](paseo.json) に登録したセットアップは、リポジトリのルートから手動でも実行できます。

```sh
sh .paseo/setup.sh
```

作業ツリーのルート、現在のブランチ、変更状況が表示されます。起動するアプリやサーバーはありません。

## 動作確認

```sh
sh .paseo/check.sh
git status --short
```

未ステージとステージ済みの差分に空白エラーや競合マーカーがなければ「差分の検査が完了しました。」と表示されます。
未追跡ファイルは検査対象外なので、状態表示で `??` の付いたファイルを別途確認します。

## 開発を再開するとき

- [個人開発の進め方](.github/CONTRIBUTING.md)
- [Paseo での開発](.paseo/README.md)
- [変更履歴](CHANGELOG.md)
- [セキュリティ対応](.github/SECURITY.md)

## ライセンス

このリポジトリにはライセンスを付与していません。
