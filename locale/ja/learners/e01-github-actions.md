---
title: GitHub Actions で Docker を使う
teaching: 30
exercises: 0
questions: GitHub Actions から Docker を使うには、どうすればよいですか？
objectives:
- Pandoc を使って、GitHub Pages でホストするウェブコンテンツを生成する
- クラウドサービスを通じて Docker をどのように使えるかを知る
keypoints: GitHub Actions からは、任意の Docker イメージを呼び出せます。
---

:::::::::::::::::::::::::::::::::::::::::  callout

このレッスンは、エピソード「クラウドでコンテナを作る」の代わりとして教えることができます。
参加者は、`git` と GitHub を使った経験がある必要があります。


::::::::::::::::::::::::::::::::::::::::::::::::::

Docker は、クラウドサービスに実行環境を提供するための業界標準になっています。
このレッスンでは、GitHub Actions の中で Docker イメージを使う方法を紹介します。
具体的な例として、進行中のどのプロジェクトにも付けられる、簡単なウェブサイトを作る気の利いた方法を示します。

# GitHub Actions

GitHub Actions は、ソフトウェアプロジェクトの保守を支える、繰り返し作業を自動化する手段です。
例えば、次のようなものがあります:

- ソフトウェアが正しく動作するかをテストする（継続的インテグレーション）
- 利用者に配布するためのコンポーネントをビルドする（継続的デプロイ）
- ドキュメントをビルドする

これらは自分のコンピュータでもできる作業ですが、次のような場合を考えてみましょう:

- ソフトウェアは自分のコンピュータでは動作するが、正しく動作するために必要な、ある重要なパッケージについて書き忘れていた。
- ソフトウェアはかつて動作していたが、前回の更新以降、何かが壊れた。
- 他の誰かがパッケージに貢献してくれたが、ドキュメントコンバーターのバージョンが違ったため、ドキュメントの見た目が変わってしまった。

これらは、起こりうる悪いことのほんの一例です。
こうした問題に対処するには、CI/CD と総称されるこれらの作業を実行するための、一貫性のある、管理された環境があることが望ましいです。
GitHub は、こうした作業を代わりに実行できます。
GitHub Actions を設定するには、GitHub Actions が読み込んで実行する、ワークフローの設定ファイル（YAML 形式）を用意します。
作業は、裏側で Docker コンテナの中で実行されます。
プロジェクトがオープンソースであれば、このサービスは完全に無料です。
競合するプラットフォームにも、構文が少し異なる同様のサービスがありますが、いずれも何らかの形のコンテナ（Docker などのコンテナ）の利用を基盤としています。
ここでは、GitHub プロジェクトを紹介する小さなウェブサイトをデプロイするために、Docker コンテナを使う例を示します。

# Pandoc で GitHub Pages にデプロイするコンテンツをビルドする

README.md ファイルがある GitHub プロジェクトがあり、それを HTML に変換して、GitHub Pages でウェブページとしてホストしたいとします。
ソフトウェアのドキュメント作成やテストでよくある問題は、関連する内容を一か所にまとめておくことです。
GitHub プロジェクトでは、その場所は README ですが、ダウンロードやドキュメントなどを見つけられる独自のウェブサイトもあれば、ずっと専門的な印象になります。
このウェブサイトは、GitHub 上のすべてのプロジェクトをまとめた、より大きなポートフォリオの一部にもなりえます。
プロジェクトの他の部分を更新するたびに、このようなページが自動的に更新されると便利です。

Markdown ファイルからウェブコンテンツを作るための素晴らしいツールが Pandoc です。
文書変換の十徳ナイフと呼べるほど、非常に多機能です。
ここでは、最も基本的な操作だけを使います。（RMarkdown に慣れている方へ: RMarkdown を支えているのが Pandoc です。）

:::::::::::::::::::::::::::::::::::::::::  callout

## なぜ Pandoc なのか？

同じことができる他のエンジンもありますが、一部の人が Pandoc を選ぶ理由となる特長を紹介します:

- （BibTeX や CSL データベースからの）引用に対応している
- （MathJax を使った）数式のレンダリング（必要に応じて番号付け可能）
- コードのハイライト
- 高いカスタマイズ性
  

::::::::::::::::::::::::::::::::::::::::::::::::::

GitHub でプロジェクトをゼロから作成し、README.md ファイルを HTML 形式に変換して、GitHub プロジェクトの別の `gh-pages` ブランチにアップロードするまでの流れを説明します。
まず、最終的な成果物がどのようなものになるかを見てみましょう。
`main` ブランチに README.md ファイルがあるプロジェクト（[こちらが例](https://github.com/jhidding/readme-pages)）があります。

![](fig/github-main-branch.png){alt='README がある GitHub プロジェクト' width="90%"}

Pandoc を使って、この README.md ファイルを、簡単な静的ウェブサイトに変換できます。

![](fig/github-io-pages.png){alt='レンダリングされた GitHub Pages' width="90%"}

GitHub で `gh-pages` ブランチに切り替えると、このページがどこからホストされているかがわかります。

![](fig/github-gh-pages-branch.png){alt='プロジェクトの gh-pages ブランチ' width="90%"}

存在するのは `index.html` ファイルと `.nojekyll` ファイルだけです。
.nojekyll ファイルは、GitHub Pages のウェブサイトを作成するときにデフォルトで使われる Jekyll によって、GitHub がリポジトリの内容を処理するのを防ぎます。
その代わりに、Pages は Jekyll の処理段階を省略して、指定されたブランチの内容を GitHub Pages のサーバーにそのままデプロイします。
では、これをどのように設定するのでしょうか？

## GitHub プロジェクトを作成する

短い `README.md` を含む GitHub プロジェクトを作成します。手順は次のとおりです:

- `github.com` にアクセスし、ログインしていることを確認する
- 右上の緑色の「New」ボタンをクリックし、フォームに入力して、新しいプロジェクトを作成する
- 新しいプロジェクトを自分のコンピュータにクローンする。手順は GitHub のダイアログに表示されます。また、[Software Carpentry の Git によるバージョン管理のレッスン](https://swcarpentry.github.io/git-novice/07-github/index.html)（英語）や、以下の例も参考になります:

```source
git clone <your-repo-url>
cd <repo-name>
```

## Pandoc でウェブサイトを作成する

リポジトリをクローンしたので、Pandoc を使って、ローカルで HTML を生成できます。
Pandoc は汎用の文書変換ツールです。
さまざまな種類の Markdown、HTML、LaTeX、Word、RTF、rst など、非常に多くのファイル形式の間で、読み込みと書き出しを行います。
ここでは、Markdown から静的ウェブサイトを生成するために使います。

まず、pandoc がインストールされたコンテナをダウンロードして実行し、pandoc のバージョンを確認しましょう。

```source
docker container run pandoc/core --version
```

```output
Unable to find image 'pandoc/core:latest' locally
latest: Pulling from pandoc/core
f84cab65f19f: Pull complete
f95e84a31132: Pull complete
5d5ebbd90555: Pull complete
d084fb969d20: Pull complete
Digest: sha256:af1d118e3280ffaf6181af5a9f87ef0c010af9b5877053b750be33d0c47cc6ce
Status: Downloaded newer image for pandoc/core:latest
pandoc 2.12
Compiled with pandoc-types 1.22, texmath 0.12.1.1, skylighting 0.10.4,
citeproc 0.3.0.8, ipynb 0.1.0.1
User data directory: /root/.local/share/pandoc
Copyright (C) 2006-2021 John MacFarlane. Web:  https://pandoc.org
This is free software; see the source for copying conditions. There is no
warranty, not even for merchantability or fitness for a particular purpose.
```

次に、`docker container run` コマンドに、現在のディレクトリと `README.md` ファイルを指定して、`README.md` ファイルに対して pandoc を実行します:

```source
docker container run --mount type=bind,source=${PWD},target=/tmp pandoc/core /tmp/README.md
```

```output
<h1 id="readme-pages">readme-pages</h1>
<p>Example for generating GitHub.io pages from Readme with Pandoc.</p>
```

ここで、`--mount type=bind,source=${PWD},target=/tmp` フラグは、`${PWD}` にあるディレクトリを、コンテナの中で `/tmp` として利用できるようにする、という意味です。
これで `pandoc` は、ソースファイル（`README.md`）を読み込んで HTML に変換できます。
この HTML は有効ですが、単独の HTML 文書としての完全な構造にはなっていません。
そのためには、pandoc コマンドに `--standalone` 引数を追加する必要があります。
また、出力をリダイレクトして、`build` ディレクトリに HTML ファイルを作成できます。

```source
mkdir -p build
docker container run --mount type=bind,source=${PWD},target=/tmp pandoc/core /tmp/README.md --standalone --output=/tmp/build/index.html
```

```output
[WARNING] This document format requires a nonempty <title> element.
  Defaulting to 'README' as the title.
  To specify a title, use 'title' in metadata or --metadata title="...".
```

警告メッセージを抑制するには、`README.md` ファイルの先頭に次の行を追加します:

```
---
title: Hello, Pandoc
---
```

あるいは、前述の `--metadata title="..."` をコマンドラインに追加します。

これらの変更をすべて行い、目的の出力が得られたら、次のコマンドで確認できます:

```source
cat build/index.html
```

```output
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml" lang="" xml:lang="">
<head>
  <meta charset="utf-8" />
... etc
```

これで、ウェブサイトのデプロイのワークフローをテストできました。GitHub にあるソースファイルがあれば、Docker コンテナとコマンドを使って、ウェブサイトを生成できます。
次は、この過程を GitHub Actions で自動化したいと思います。

## GitHub Actions でデプロイを自動化する

GitHub Actions は、継続的インテグレーションとデプロイを自動化するクラウドサービスです。
つまり、コミットのたびに、GitHub にウェブサイトを自動的にビルドさせ、`github.io` で公開できます。

先ほど作成した GitHub プロジェクトのページに移動して、「Actions」をクリックします。
まだ有効なワークフローがないので、すぐに新しいワークフローを作成するメニューが表示されます。
テンプレートはスキップして、「set up a workflow yourself」をクリックします。
設定の形式は YAML です。

最初の項目は、ワークフローの**名前**です

```yaml
name: Deploy pages
```

次に、このワークフローを**いつ**実行するかを指定します。ここでは、`main` ブランチに内容がプッシュされるたびに実行します

```yaml
on:
  push:
    branches:
      - main
```

次に、GitHub に**何を**するかを指示します。

```yaml
jobs:
  # a free machine-readable name for this job
  deploy:
    # Set permissions for this specific job to enable it to write to the gh-pages branch
    permissions:
      contents: write
    # specify the base operating system
    runs-on: ubuntu-latest
    steps:
      # fetch the contents of the repository
      - name: Checkout repo content
        uses: actions/checkout@v2
      - name: Prepare build environment
        run: |   # multiple Bash commands follow
          mkdir -p build
          touch build/.nojekyll
```

ここからが Docker の部分です:

```yaml
      - name: Run pandoc
        # Always specify a version!
        uses: docker://pandoc/core:2.12
        with:
          args: >-  # multi-line argument
            --standalone
            --output=build/index.html
            README.md
      - name: Deploy on github pages
        # Use a third-party plugin to upload the content
        uses: JamesIves/github-pages-deploy-action@4.1.0
        with:
          branch: gh-pages
          folder: build
```

先ほどのコマンドラインに見覚えがあるかもしれません。
`--mount` フラグを指定する必要がないことに注意してください。
GitHub Actions は、ファイルが正しい場所にあるように、Docker 環境を整えてくれます。
最後のステップで、`build` ディレクトリを `gh-pages` ブランチにアップロードします。

最後に、このリポジトリで GitHub Pages を有効にします。「Settings」タブに移動して、「GitHub Pages」までスクロールします。
そこで、`gh-pages` ブランチのルートフォルダを選択します。
数秒から数十秒後に、ページが公開されるはずです。

# 参考資料

- [Pandoc the universal document converter](https://pandoc.org)（英語）
- [GitHub Actions のドキュメント](https://docs.github.com/en/actions)
- [GitHub Pages deploy action](https://github.com/marketplace/actions/deploy-to-github-pages)（英語）
- [Pandoc action example](https://github.com/pandoc/pandoc-action-example)（英語）



<!--  LocalWords:  keypoints links.md endcomment Dockerfile
 -->

<!--  LocalWords:  bitbucket-pipelines.yml
 -->
