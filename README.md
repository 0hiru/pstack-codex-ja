# pstack for Codex 日本語版

Lauren Tan の [pstack](https://github.com/cursor/plugins/tree/main/pstack) を、ローカルの Codex 向けに再構成しました。実装、レビュー、コード調査、影響範囲の確認、性能改善、作業再開の手順を収録しています。

このリポジトリを Codex で開くと、`.agents/skills` のスキルを呼び出せます。別のプロジェクトで使うには、必要なスキルのフォルダを丸ごとそのプロジェクトの `.agents/skills` にコピーします。

- `$pstack-build 保存済みの検索条件を一覧画面から選び、再読み込み後も復元できるようにして`
- `$pstack-build 並び順が次のページで元に戻る。原因を確かめて直して`
- `$pstack-build 一覧と詳細の重複した変換処理を、出力を維持しながら整理して`
- `$pstack-review このブランチの差分を、上の仕様に照らしてレビューして`

- `$pstack-understand このキャッシュはいつ更新される？ この設計を選んだ経緯も調べて`
- `$pstack-impact 保存形式を変更すると、既存データと別クライアントにどう影響する？`
- `$pstack-perf 一覧を開くのが遅い。計測してボトルネックを直して`
- `$pstack-resume このブランチを引き継いで、残りの検証を進めて`

Codex 単独でも実行できる手順です。原典の著作権と MIT ライセンスは [LICENSE](LICENSE) に記載しています。
