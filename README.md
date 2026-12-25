# sendai_rubykaigi

ERB に埋め込まれた Ruby を RuboCop で検査するツールを調査するリポジトリです。
仙台Ruby会議03（2026-11-21）での発表のために始めた調査を、発表とは別に継続して更新しています。

## 構成

| パス | 内容 |
|---|---|
| [research/](research/README.md) | 調査の結果。既存の ERB linter の比較、[tk0miya/rubocop-herb](https://github.com/tk0miya/rubocop-herb) の実装、ERB に合わない cop の分類 |
| [research/repro/](research/repro/README.md) | 調査の検証環境。検証用 ERB、ツールの設定、実行結果 |
| [slides/](slides/) | 発表スライド（[slides.pdf](slides/slides.pdf)）と、その構成と出典（[outline.md](slides/outline.md)） |
| [proposal.md](proposal.md) | 発表のプロポーザル |

調査の内容は [research/README.md](research/README.md) の「まとめ」から読んでください。

## 発表時点の内容

発表時点の状態には、タグ [`sendai-rubykaigi-03`](https://github.com/tk0miya/sendai_rubykaigi/tree/sendai-rubykaigi-03) を付けています。

`slides/` は確定済みで、調査の更新には追従しません。
スライドの数値、`research/` へのリンク、コマンド名は発表時点のものなので、出典をたどるときはタグの時点の `research/` を見てください。
