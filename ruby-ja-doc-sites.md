# Ruby の日本語リファレンスマニュアル

author
:   Kazuhiro NISHIYAMA

institution
:   株式会社Ruby開発

content-source
:   福岡Rubyist会議05

date
:   2026-02-28

allotted-time
:   9m

theme
:   lightning-simple

# self.introduction

- 西山 和広
- github など: `@znz`
- Ruby のコミッター
- <https://github.com/rurema> の管理者

# るりまとは?

- Japanese Ruby reference manual
  Rubyリファレンスマニュアル刷新計画
- <https://github.com/rurema>
  - [rurema/doctree](https://github.com/rurema/doctree) - ドキュメントのソース
  - [rurema/bitclust](https://github.com/rurema/bitclust) - るりま用の独自システム
  - [rurema/generated-documents](https://github.com/rurema/generated-documents) - 生成したHTML

# 閲覧用サイト

- 公式サイト <https://docs.ruby-lang.org/ja/>
  - <https://docs.ruby-lang.org/ja/latest/> 常に最新安定版
  - <https://docs.ruby-lang.org/ja/4.0/> バージョンごと
  - <https://docs.ruby-lang.org/ja/3.4/> バージョンごと
  - <https://docs.ruby-lang.org/ja/master/> 常に開発版
- るりまサーチ <https://docs.ruby-lang.org/ja/search/>
  - Groonga, Rroonga を使った専用検索システム

# ドキュメント更新の流れ

- `rurema/doctree` のドキュメントを更新
  - 「Rubyリファレンスマニュアル刷新計画」以前のドキュメントで使われていた *RD* 記法をベースにした *bitclust 独自記法*
- bitclust で変換
  - バージョンごとの独自データベースに変換
    - *るりまサーチ* もこのデータベースを参照
  - `generated-documents` の GitHub Actions で HTML 生成と `generated-documents` への反映
- 自動で git pull して docs.ruby-lang.org に反映、るりまサーチのインデックス更新

# ドキュメントの内容の現状

- 最近のバージョンにおいついていないところがある
  - 何がおいついていないのかもまとまっていない
  - メソッドごとの対応はしやすいので、参照したときに古ければコントリビュートチャンス
  - 文法の変更などの対応状況は未確認
  - NEWS の翻訳もおいついていない
    - PR が作成されているバージョンもあるがレビューがおいついていない

# 今後の予定

- bitclust の Markdown 対応
  - 貢献してもらいやすくするため
- bitclust の使い方のドキュメントをまとめなおし
  - コントリビュートしてもらうときの手順など
  - 現在は使えなくなっているツールなども残っているかも
  - コントリビュートチャンス
- `docs.ruby-lang.org/ja/` の改善

# 今でも手伝ってほしいこと

- ドキュメントの更新
  - メソッドの追加・変更・削除は手をつけやすい
  - 「Ruby x.y 対応」の issue の作成やメンテナンス
  - 未翻訳の NEWS などの翻訳やレビュー
  - 文法などのクラスやメソッド以外のドキュメントの構成
- 開発ドキュメントの更新
  - bitclust の使い方のまとめなおし
    - pull request 作成までの動作確認方法など
  - よく使うコマンド一覧の作成など
  - 現在は使えない機能や制限があれば追記

# 最近やっていること

- bitclust の rbs 追加ブランチ再開
  - AI でレビューしてもらってほぼ良さそう
  - steep の regression っぽいところにひっかかったので issue で報告
    - いったん steep のバージョンを下げて PR にするかも
- マージ後に本格的に Markdown 対応開始予定
  - 対応方針などはまだ考え中

# 最後に

- ドキュメントの誤字脱字なども含めて
  <https://github.com/rurema/doctree/issues>
  でいつでも受け付け中
- issues に対応してくれる人も増えてほしい
  - 人が少ないので放置されがち
- pull request のレビューをする人も増えてほしい
  - pull request 作成までの手順とかもまとまっていると良さそう
- 何かあれば ruby-jp Slack の #rurema もどうぞ

# スポンサー

Ruby開発では一緒に働いてくれる方を募集しています
