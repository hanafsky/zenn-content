---
title: "Claude CodeでJuliaをvibe codingする"
emoji: "💬"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: [julia, claude code, mcp, vibe coding]
published: false
---

## Juliaでvibe codingするときの問題

Juliaは「書きやすい・読みやすい・速い」の三拍子が揃った言語です。
しかし最大の泣きどころとして、初回のコード実行が遅い――いわゆるTTFX（Time To First eXecution）問題があります。

Pythonでvibe codingをしていると、`python "import numpy as np..."` のように端末からコードスニペットを直接評価する場面がよくあります。
たとえば、エラーの原因を推定・検証するために、わざわざファイルに書くほどでもないちょっとしたコードを試す、といった使い方です。

こうした使い方は人間にはあまり馴染みがないかもしれませんが、AIエージェントにとっては、ファイルを作らずにコードを直接評価できるほうが手軽で効率的です。
ところが、Juliaはコードを実行するたびにコンパイルが走るため、この「ちょっと試す」が非常に重くなってしまいます。

すでに立ち上がっているREPLにコードスニペットを渡し、その結果をAIが受け取れるようにすれば、TTFX問題を回避できます。
このような発想で生まれた（と思われる）のが、julia-mcpです。

筆者は、julia-mcpを使って効率的にコードを試しつつ、Literate.jlのスタイルを踏襲したコードを生成することで、他のドキュメント形式にも容易に変換できるようにするskillを開発しました。

本記事では、julia-mcpを活用してJuliaで快適にvibe codingを行うためのTipsを紹介します。


## 準備

### 前提

Julia、Git、Node.jsがインストール済みであることを前提とします。
（Claude CodeなどのAIエージェントも使用可能であるとします。）

また、julia-mcpはPythonのパッケージランナーである[uv](https://docs.astral.sh/uv/)を使って依存関係を自動管理するため、uvもインストールしておいてください。

Juliaのグローバル環境に以下のパッケージを入れておくと便利です。

- **Revise.jl** -- コード変更をセッション再起動なしで反映してくれます
- **TestEnv.jl** -- テスト環境の自動有効化に使われます

### julia-mcpの設定

まず、julia-mcpのリポジトリを任意のディレクトリにクローンします。

```bash
git clone https://github.com/aplavin/julia-mcp.git
```

次に、Claude Codeにjulia-mcpをMCPサーバーとして登録します。`--scope user` を指定すると全プロジェクトで使えるようになります。

```bash
claude mcp add --scope user julia -- uv run --directory /path/to/julia-mcp python server.py
```

`/path/to/julia-mcp` の部分は、先ほどクローンしたディレクトリの絶対パスに置き換えてください。Python依存関係のインストールは `uv` が自動で行うため、手動での `pip install` は不要です。


### skillのインストール
`npx skills` コマンドでskillをインストールします。

```node
npx skills add hanafsky/julia-skills --skills julia-vibe-coding
```

これでclaude codeから /julia-vibe-coding でスキルを呼び出せるはずです。


## いざvibe

### 


