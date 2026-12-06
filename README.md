# pstack for Codex 日本語版

Lauren Tan の [pstack](https://github.com/cursor/plugins/tree/main/pstack) を、ローカルの Codex 向けに再構成しました。実装、レビュー、コード調査、影響範囲の確認、性能改善、作業再開、依頼の整理の手順を収録しています。

このリポジトリを Codex で開くと、`.agents/skills` のスキルを呼び出せます。別のプロジェクトで使うには、必要なスキルのフォルダを丸ごとそのプロジェクトの `.agents/skills` にコピーします。

- `$pstack-build 保存済みの検索条件を一覧画面から選び、再読み込み後も復元できるようにして`
- `$pstack-build 並び順が次のページで元に戻る。原因を確かめて直して`
- `$pstack-build 一覧と詳細の重複した変換処理を、出力を維持しながら整理して`
- `$pstack-review このブランチの差分を、上の仕様に照らしてレビューして`

- `$pstack-understand このキャッシュはいつ更新される？ この設計を選んだ経緯も調べて`
- `$pstack-impact 保存形式を変更すると、既存データと別クライアントにどう影響する？`
- `$pstack-perf 一覧を開くのが遅い。計測してボトルネックを直して`
- `$pstack-resume このブランチを引き継いで、残りの検証を進めて`

- `$pstack-in-your-own-words この依頼で何を達成したいと理解したか、着手前に言い直して`
- `$pstack-sharpen 「一覧が遅いので直して」を、調査と検証まで伝わる依頼文にして`
- `$pstack-reframe 設定変更を複数の画面に反映したい。どんな設計上の問題なのか整理して`

- `$pstack-verify 一覧の並び順を変えて次のページへ進んでも維持されることを、繰り返し確認できる手順にして`

## 足す前に引く

新しい分岐や抽象化を作る前に、既存の仕組みで要件を満たせるか、今回触る範囲から重複や不要な処理を取り除けるかを考えます。たとえば同じ表示条件を複数の画面が判定しているなら、さらに判定を増やす前に、既存の共通の判断箇所に寄せられるかを確かめます。判断の基準は、守るべき振る舞いを保ち、今後読む箇所や変更する箇所を減らせるかです。 [本家の原則](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-subtract-before-you-add/SKILL.md)

Codex 単独でも実行できる手順です。原典の著作権と MIT ライセンスは [LICENSE](LICENSE) に記載しています。
