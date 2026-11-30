---
title: クラウドでコンテナを作る
teaching: 20
exercises: 0
questions: クラウドで Docker コンテナを作るには、どうすればよいですか？
objectives:
- クラウドで Docker イメージからコンテナを作成する方法を実演する
- Bitbucket リポジトリ保管サービスが提供するコンテナ機能を、初めて体験する
keypoints:
- ウェブブラウザだけで、クラウドの計算リソース上に Docker コンテナを作成できます。
- Bitbucket は、リポジトリ内のファイルの変更に応じて、計算を実行する Docker コンテナを作成できる、オンラインのリポジトリ保管サービスです。
---

## コンテナはクラウドコンピューティングのプラットフォーム上で作成できる

クラウドコンピューティングのプラットフォーム上（いわゆる「クラウド」）でコンテナを作成する方法はたくさんあります。
現在、ほとんどの商用クラウドプロバイダーが、コンテナのホスティングサービスを提供しています。このサービスは、Docker Hub に接続して、指定したコンテナイメージを取得し、コンテナが使用した時間とリソースに対して課金します。
コンテナのホスティングは通常、提供されている完全な仮想化サービスよりも、かなり安価です。

また、ほとんどのクラウドプロバイダーでは、アカウントを最初に作成したときに、無料で使えるサインアップクレジットがもらえることにも注意してください。

ただし、このレッスンでは、代わりに優れたソフトウェアプロジェクトのリポジトリプラットフォームである Bitbucket を使います。Bitbucket では、選んだコンテナを実行できる時間（分）が、月ごとに割り当てられています。
Bitbucket では、ソフトウェアプロジェクト内のファイルの変更に応じて、コンテナを作成できます。

:::::::::::::::::::::::::::::::::::::::::  callout

## 公開ソフトウェアのリポジトリを保管できる優れたサイトはたくさんある

- Bitbucket、GitHub、GitLab はいずれも、似た機能を実現していることに注意してください。
- Bitbucket が提供するコンテナベースの機能は、GitHub の同等の機能よりも使いやすいですが、GitHub も GitHub Actions の機能を一般公開すれば、すぐに追いつくでしょう。
  

::::::::::::::::::::::::::::::::::::::::::::::::::

### Bitbucket アカウントを使って、クラウドでコンテナを実行する

`git` バージョン管理ツールを使えることは、このセッションの前提ではないため、Bitbucket を一般的ではない方法で使います。
それでも、自分の管理下で、選んだコンテナが Bitbucket のクラウドサーバー上で実行される様子を、はっきりと確認できるはずです。

- ウェブブラウザのウィンドウを開き、[https://bitbucket.org/](https://bitbucket.org/) にアクセスします。
- Bitbucket アカウントにログインします。
- ページの左上付近にある「create」ボタン（メニューが展開されていない場合は「+」だけ）をクリックします。
- 表示された Create メニューで、「Repository」を選びます。
- 「Create new repository」フォームに入力します:
  - リポジトリ名を決めます。私は「use-my-container」にしますが、皆さんも同じ名前にしてかまいません。
  - リポジトリを公開にするため、「This is a private repository」のチェックを外しました。
  - 詳細設定を含め、他の項目はデフォルトのままで問題ありません。
- 「Create repository」ボタンをクリックします。
- Bitbucket の目的はコードやデータのリポジトリをホストすることなので、「Let's put some bits in your bucket」という見出しのページが表示されます。しかし、この流れは無視して、代わりに、左から 2 番目のメニューにある「Pipelines」をクリックします。
- Bitbucket Pipelines を紹介するページが表示されるはずです。このページには、（無料アカウントでは）月に 500 分を無料で使えると書かれています。これは、Bitbucket のクラウドサーバー上で、コンテナを実行できる時間（分）です。下部中央にある「Start using Pipelines」リンクをクリックするだけです。
- 表示された「Choose a language template」という見出しの下で、「Other」のプルダウンメニューを選び、その一覧の一番下にある「Other」を選択します。
- 「bitbucket-pipelines.yml」ファイルの例が表示されれば問題ありません。次のセクションに進んでください。

### ウェブ上でリポジトリの `bitbucket-pipelines.yml` ファイルを編集する

「bitbucket-pipelines.yml」という見出しのウェブベースのテキストエディタが表示されているはずです。
私の画面では 13 行あり、すべての行に、エディタの左側に行番号が振られています。

Bitbucket Pipelines では、例えば Bitbucket プロジェクト内のファイルが変更されたときに、実行するソフトウェアツールを指定できます。
Bitbucket のサーバーは、ソフトウェアツールを Docker コンテナの中で実行するので、Bitbucket Pipelines では、Docker Hub から取得する Docker イメージを指定できます。

リポジトリの `bitbucket-pipelines.yml` ファイルを、次の例のように変更します。ただし、Docker Hub のユーザー ID（例では alice）を自分のものに置き換える必要があることに注意してください。
また、使われている言語（YAML）ではインデントに意味があるため、インデントが行ごとに揃っていることを確認してください。

```
image: alice/my-container

pipelines:
  default:
    - step:
        script:
          - /bin/cat /root/my_message
```

「commit file」ボタンをクリックします。
`bitbucket-pipelines.yml` ファイルをコミットすると、Bitbucket Pipeline が、指定した Docker イメージを Docker Hub からダウンロードし、実行する計算の進行状況を表示します。

（以前に行ったように）`docker run` コマンドを使うと、コンテナは作成された後に、Dockerfile で指定されたデフォルトの動作（`CMD` の行など）を実行します。
Bitbucket Pipelines では、これらのデフォルトの動作は無効になり、代わりに `bitbucket-pipelines.yml` の「script:」セクションに書かれたコマンドが使われます。
同じインデントレベルのハイフンは、箇条書きとして扱われることに注意してください。
この `script:` のリストには項目が一つしかなく、それは `/bin/cat /root/my_message` というコマンドです。

パイプラインが正常に実行されると、ページの上部付近に、チェックマークのアイコンが付いた緑色の見出しが表示されます。
ページの右側には、次の見出しが表示されるはずです:

- Build step
- `/bin/cat /root/my_message`
- Build teardown

`/bin/cat /root/my_message` の見出しをクリックすると、自分で設定したメッセージが表示されたことがわかるはずです。

このコンテナが重要な計算作業を行っているとは言いがたいですが、それでも、自分で作成した Docker イメージをクラウドで実行できることを示せました。
さらに、あなたのイメージからコンテナを作成してくれる多くのクラウド事業者は、無料アカウントしか持っていなくても、手厚い無料枠を提供しています。

<!-- Going further section

## Digital Ocean hosting

Cloud providers such as Digital Ocean -->

<!--  LocalWords:  keypoints links.md endcomment Dockerfile
 -->

<!--  LocalWords:  bitbucket-pipelines.yml
 -->
