---
title: より複雑なコンテナイメージを作る
teaching: 30
exercises: 30
---

::::::::::::::::::::::::::::::::::::::: objectives

- ビルド時に Docker コンテナイメージにファイルを含める方法を説明する
- Docker コンテナから Docker ホスト上のファイルにアクセスする方法を説明する

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: questions

- ローカルのファイル（データファイルなど）を、ビルド時にコンテナイメージに追加するには、どうすればよいですか？
- 実行中の Docker コンテナの中から、ホストシステム上のファイルにアクセスするには、どうすればよいですか？

::::::::::::::::::::::::::::::::::::::::::::::::::

自分のコンテナイメージを作成して使うには、前の例よりも多くの情報が必要になることがあります。
コンテナイメージには含まれていない、コンテナの外にあるファイルを使いたい場合もあるでしょう。その場合は、ファイルをコンテナイメージにコピーするか、ホストシステム上の既存の場所から、実行中のコンテナ内で見えるようにします。
また、実行中のコンテナやコンテナイメージの中にソフトウェアをインストールする方法を、少し学びたいかもしれません。
このエピソードでは、コンテナの実行やコンテナイメージのビルドに関する、こうした発展的な内容を取り上げます。
例は徐々に複雑になっていきますが、日常的なコンテナやコンテナイメージの使い方のほとんどは、このページの最初の 1～2 つのセクションで実現できます。

## コンテナの外にあるスクリプトやファイルを使う

シェルで、`docker-intro` フォルダの中にある `sum` フォルダに移動して、中のファイルを見てみましょう。

```bash
$ cd ~/Desktop/docker-intro/sum
$ ls
```

このフォルダには、`Dockerfile` と、`sum.py` という Python スクリプトの両方があります。
先ほど作成した `alpine-python` コンテナイメージをもとにしたコンテナを使って、このスクリプトを実行してみたいとします。

:::::::::::::::::::::::::::::::::::::::  challenge

## コンテナを実行する

問題: `alpine-python` コンテナから Python を実行するには、どのコマンドを使いますか？


:::::::::::::::  solution

## 解答

alpine-python コンテナイメージからコンテナを実行するには、次のようにします:

```bash
$ docker container run alice/alpine-python
```

何が起こるでしょうか？
このコンテナイメージのビルドに使った `Dockerfile` には、`["python3", "--version"]` を指定した `CMD` があったため、上のコマンドは、イメージからコンテナを起動し、`python3 --version` コマンドを実行して終了するだけです。
ターミナルには、インストールされている Python のバージョンが表示されたはずです。

代わりに、対話的な Python ターミナルを実行したい場合は、`docker container run` を使って、コンテナイメージに組み込まれているデフォルトの実行コマンドを上書きできます。
次のように実行します:

```bash
$ docker container run -it alice/alpine-python python3
```

`-it` は、実行中のコンテナへの対話的なターミナル接続を設定するよう Docker に指示します。そのうえで、コンテナの中で `python3` コマンドを実行するよう指示しているので、対話的な Python インタープリタのプロンプトが表示されます。
_（終了するには `exit()` と入力します！）_

:::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::::

コンテナと Python スクリプトを実行してみると、何が起こるでしょうか？

```bash
$ docker container run alice/alpine-python python3 sum.py
```

```output
python3: can't open file '//sum.py': [Errno 2] No such file or directory
```

:::::::::::::::::::::::::::::::::::::::  challenge

## No such file or directory（そのようなファイルやディレクトリはありません）

問題: このエラーメッセージは何を意味していますか？ コンテナの中の Python が、スクリプトを見つけたり開いたりできないのはなぜでしょうか？

これは考えてもらうための問題です。答えは、以下の内容で探っていきます。

::::::::::::::::::::::::::::::::::::::::::::::::::

ここでの問題は、コンテナとそのファイルシステムが、ホストコンピュータのファイルシステムとは別のものであることです。
コンテナは、実行中、自分の外にあるものを何も見ることができず、コンピュータ上のファイルもすべて見えません。
（コンテナの中の）Python と、（コンテナの外のホストコンピュータにある）スクリプトを使うには、コンピュータ上のディレクトリとコンテナの間にリンクを作る必要があります。
このリンクは「マウント」と呼ばれます。USB ドライブやその他の外付けハードドライブをコンピュータに接続したときに自動的に行われるのと同じことで、その中身が、あたかも自分のコンピュータ上にあるかのように見えます。

`docker container run` に追加のオプションを指定することで、コンピュータと実行中のコンテナの間にマウントを作成できます。
また、現在の作業ディレクトリに置き換えられる変数 `${PWD}` も使います。
オプションは次のようになります:
`--mount type=bind,source=${PWD},target=/temp`

これは、（ホストコンピュータ上の）現在の作業ディレクトリ（ソース）を、これから起動するコンテナの中で*見える*ようにし、このコンテナの中ではそのディレクトリを `/temp`（ターゲット）という名前にする、という意味です。

:::::::::::::::::::::::::::::::::::::::::  callout

## マウントの種類

マウントの `type=bind` を指定していることに気づいたかもしれません。Docker では、他の種類のマウント（`volume` や `tmpfs` など）も使えます。
他の種類のマウントや、それらの違いは、より発展的な話題なので、このコースでは取り上げません。
さまざまなマウントの種類についての詳しい情報は、[Docker のドキュメント](https://docs.docker.com/storage/)にあります。


::::::::::::::::::::::::::::::::::::::::::::::::::

では、コマンドを実行してみましょう:

```bash
$ docker container run --mount type=bind,source=${PWD},target=/temp alice/alpine-python python3 sum.py
```

しかし、同じエラーが出てしまいます！

```output
python3: can't open file '//sum.py': [Errno 2] No such file or directory
```

この最後の部分は少しややこしいです。自分がコンテナの*中*にいるつもりになることを、しっかり意識する必要があります。
`sum.py` ファイルはどこにあるでしょうか？ `/temp` にマップされたディレクトリの中にあるので、スクリプトへのパスにそれを含める必要があります。
次のコマンドで、必要な結果が得られるはずです:

```bash
$ docker container run --mount type=bind,source=${PWD},target=/temp alice/alpine-python python3 /temp/sum.py
```

コンテナの実行中に `/temp` ディレクトリにファイルを作成すると、そのファイルはホストのファイルシステムの元のディレクトリに現れ、コンテナが停止した後もそこに残ることに注意してください。

:::::::::::::::::::::::::::::::::::::::::  callout

## その他のよく使われる Docker run のフラグ

Docker run には、動作を変えるための便利なフラグが他にもたくさんあります。
よく使われるものとして、`-w` と `-u` があります。

`--workdir`／`-w` フラグは、作業ディレクトリを設定します。つまり、実行するコマンドを、指定したディレクトリの中で実行します。
例えば、次のコードは、最新の ubuntu イメージから起動したコンテナの `/home/alice` ディレクトリで `pwd` コマンドを実行し、`/home/alice` と表示します。
ディレクトリがイメージの中に存在しない場合は、作成されます。

```
docker container run -w /home/alice/ ubuntu pwd
```

`--user`／`-u` フラグは、コンテナを実行するユーザー名を指定します。
マウントしたフォルダにファイルを書き込むときに、`root` ではなく、自分自身のユーザーとグループとして書き込みたい場合に便利です。
`-u` フラグのよくある例は `--user $(id -u):$(id -g)` で、現在のユーザーの ID とグループを取得し、そのユーザーとしてコンテナを実行します。

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::  challenge

## 演習: スクリプトを調べる

上の `docker container run` コマンドを使って、スクリプト名の後ろに数字を指定すると、何が起こりますか？

:::::::::::::::  solution

## 解答

このスクリプトは [Python Wiki](https://wiki.python.org/moin/SimplePrograms) から引用したもので、引数として渡されたすべての数を足し合わせるようになっています。



:::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::  challenge

## 演習: オプションを確認する

Docker コマンドがずいぶん長くなりました！ 上の Docker コマンドの各部分を順に見て、それぞれが何をしているか説明できますか？ Docker コマンドの主な構成要素は、どのように特徴づけられるでしょうか？

:::::::::::::::  solution

## 解答

上のコマンドの各部分の内訳は次のとおりです

- `docker container run`: Docker を使ってコンテナを実行する
- `--mount type=bind,source=${PWD},target=/temp`: 現在の作業ディレクトリ（`${PWD}`）を、コンテナの中の `/temp` というフォルダとして接続する
- `alice/alpine-python`: コンテナの実行に使うコンテナイメージの名前
- `python3 /temp/sum.py`: コンテナの中で実行するコマンド

より一般的には、Docker コマンドはすべて次の形になります:
`docker [action] [docker options] [docker container image] [command to run inside]`

:::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::  challenge

## 演習: 対話的な作業

ディレクトリのマウントオプションを使いながら、コンテナを対話的に実行してみましょう。
ホストコンピュータに接続されているフォルダを見つけられますか？ 中には何がありますか？

:::::::::::::::  solution

## 解答

コンテナを対話的に実行する docker コマンドは次のとおりです:

```bash
$ docker container run --mount type=bind,source=${PWD},target=/temp -it alice/alpine-python sh
```

コンテナの中に入ったら、`/temp` フォルダに移動して、その中身がホストコンピュータ上のファイルと同じであることを確認できるはずです:

```bash
/# cd /temp
/# ls
```

:::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::::

ディレクトリのマウントは、コンテナの中のソフトウェアを、さまざまな入力ファイルに対して実行したいときに、とても便利です。
それ以外の状況では、データの決定版をコンテナイメージに永続的に追加して、保存・アーカイブしたい場合もあるでしょう。それを次に説明します。

## スクリプトとデータをコンテナイメージに含める

次の課題は、自分のファイルをコンテナイメージに追加することです。これは、完成した解析を共有する場合や、データを含む解析全体のアーカイブ用コピーを持っておきたい場合にしたくなることです。
`sum.py` スクリプトが完成したとして、これをコンテナイメージそのものに追加したいとします。

シェルでは、まだ `docker-intro` フォルダの中の `sum` フォルダにいるはずです。

```bash
$ pwd
```

```bash
$ /Users/yourname/Desktop/docker-intro/sum
```

これまで使ってきた `Dockerfile` に新しい行を追加して、`sum.py` のコピーを作成しましょう。
これには `COPY` キーワードを使います。

```
COPY sum.py /home
```

この行によって、Docker はファイルを自分のコンピュータからコンテナのファイルシステムにコピーします。
前と同じようにコンテナイメージをビルドしますが、今回は別の名前を付けます:

```bash
$ docker image build -t alice/alpine-sum .
```

:::::::::::::::::::::::::::::::::::::::::  callout

## Dockerfile のコマンドの順序の重要性

`docker image build` を実行すると、`Dockerfile` に書かれた順序でビルドが実行されます。
この順序は再ビルドのときに重要で、通常は `RUN` コマンドを `COPY` コマンドより前に置きたいところです。

Docker は、コマンドのレイヤーを順番にビルドします。
これは、コンテナイメージを再ビルドする必要があるときに重要になります。
`Dockerfile` の後ろのほうのレイヤーを変更してコンテナイメージを再ビルドした場合、Docker は、それより前のレイヤーを再ビルドする必要がなく、代わりに保存されている（「キャッシュ」と呼ばれます）レイヤーを使います。

例えば、`sum.py` の代わりに `multiply.py` をコンテナイメージにコピーしたい場合を考えてみましょう。
`COPY` の行が `RUN` の行より前にあると、イメージ全体を再ビルドする必要があります。
`COPY` の行が後にあれば、前回のビルドでキャッシュされた `RUN` のレイヤーが使われ、`COPY` のレイヤーだけが再ビルドされます。

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::  challenge

## 演習: うまくいきましたか？

コンテナを対話的に実行する方法を覚えていますか？ このコンテナイメージで試してみましょう。
コンテナの中に入ったら、Python スクリプトを実行してみてください。

:::::::::::::::  solution

## 解答

次のようにして、コンテナを対話的に起動できます:

```bash
$ docker container run -it alice/alpine-sum sh
```

コンテナの中では、次のように python コマンドを実行できるはずです:

```bash
/# python3 /home/sum.py
```

:::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::::

この `COPY` キーワードを使うと、公開したり記録として使ったりしたいコンテナイメージに、自分のスクリプトやデータを入れることができます。
ただし、スクリプトを絶えず変更・編集している場合は、スクリプトをコンテナイメージの中に入れるのは、必ずしもよい考えではありません。
その場合は、前のセクションで行ったように、コンテナの外からスクリプトを参照するのがよいでしょう。
サイズについても慎重に考える必要があります。`docker image ls` を実行すると、画面の右端に各コンテナイメージのサイズが表示されます。
コンテナイメージが大きくなるほど、手軽にダウンロードするのが難しくなります。

:::::::::::::::::::::::::::::::::::::::::  callout

## セキュリティに関する警告

パスワード、トークン、セキュアアクセストークンなどのログイン認証情報やその他の機密情報を、コンテナに保存してはいけません。
機密情報を保存すると、公開されたときに見つかって悪用される危険性が高くなります。


::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::::  callout

## コピーの代替手段

自分のファイルをコンテナイメージに入れるもう一つの方法は、`RUN` キーワードを使って、インターネットからファイルをダウンロードすることです。
例えば、コードが GitHub リポジトリにある場合は、Dockerfile に次の文を含めると、コンテナイメージをビルドするたびに最新バージョンをダウンロードできます:

```
RUN git clone https://github.com/alice/mycode
```

同様に、`wget` コマンドを使えば、インターネットで公開されている任意のファイルをダウンロードできます:

```
RUN wget ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/2.10.0/ncbi-blast-2.10.0+-x64-linux.tar.gz
```

上の `RUN` の例は、それぞれ（`git` と `wget` という）コマンドに依存しており、これらのコマンドがコンテナの中で使える必要があることに注意してください。Alpine などの Linux ディストリビューションでは、`RUN` 文の中で使う前に、そのようなコマンドをインストールする必要がある場合があります。


::::::::::::::::::::::::::::::::::::::::::::::::::

## `Dockerfile` のさらに高度なオプション（任意。発表や演習用）

上の例を発展させて、コンテナイメージをさらに「自動的」にできます。
いくつかのアイデアを紹介します:

### `sum.py` スクリプトを自動的に実行する

```
FROM alpine
RUN apk add --update python3 py3-pip python3-dev
COPY sum.py /home

# Run the sum.py script as the default command
CMD ["python3", "/home/sum.py"]
```

ビルドしてテストします:

```bash
$ docker image build -t alpine-sum:v1 .
$ docker container run alpine-sum:v1
```

引数なしでコンテナを実行しても問題なく動作し、`sum = 0` という結果になりますが、これでは面白くありません。
しかし、引数を渡してもうまくいきません:

```bash
docker container run alpine-sum:v1 10 11 12
```

その結果は次のようになります

```output
docker: Error response from daemon: OCI runtime create failed:
container_linux.go:349: starting container process caused "exec:
\"10\": executable file not found in $PATH": unknown.
```

これは、引数 `10 11 12` が、イメージの中の `CMD ["python3", "/home/sum.py"]` で指定されたデフォルトのコマンドを置き換える*コマンド*として解釈されるためです。
コンテナイメージからコンテナを実行するときに*常に*実行され、*かつ*コマンドラインで指定された引数を渡せるコマンドを実現するには、`Dockerfile` で `ENTRYPOINT` キーワードを使います。

```
FROM alpine

RUN apk add --update python3 py3-pip python3-dev
COPY sum.py /home

# Run the sum.py script as the default command and
# allow people to enter arguments for it
ENTRYPOINT ["python3", "/home/sum.py"]

# Give default arguments, in case none are supplied on
# the command-line
CMD ["10", "11"]
```

ビルドしてテストします:

```bash
$ docker image build -t alpine-sum:v2 .
# Most of the time you are interested in the sum of 10 and 11:
$ docker container run alpine-sum:v2
# Sometimes you have more challenging calculations to do:
$ docker container run alpine-sum:v2 12 13 14
```

:::::::::::::::::::::::::::::::::::::::::  callout

## ENTRYPOINT を上書きする

イメージの `ENTRYPOINT` を実行したくない場合もあります。
例えば、足し算だけを行う特殊なコンテナイメージがあり、コンテナを調べるために対話的なシェルが必要な場合です:

```bash
$ docker container run -it alpine-sum:v2 /bin/sh
```

とすると、次のようになります

```output
Please supply integer arguments
```

次のようにして、コンテナイメージの `ENTRYPOINT` 文を上書きする必要があります:

```bash
$ docker container run -it --entrypoint /bin/sh alpine-sum:v2
```

::::::::::::::::::::::::::::::::::::::::::::::::::

### `sum.py` スクリプトを `PATH` に追加して、直接実行できるようにする:

```
FROM alpine

RUN apk add --update python3 py3-pip python3-dev

COPY sum.py /home
# set script permissions
RUN chmod +x /home/sum.py
# add /home folder to the PATH
ENV PATH /home:$PATH
```

ビルドしてテストします:

```bash
$ docker image build -t alpine-sum:v3 .
$ docker container run alpine-sum:v3 sum.py 1 2 3 4
```

:::::::::::::::::::::::::::::::::::::::::  callout

## Dockerfile を書くときのベストプラクティス

Dockerfile を書くときに使えるベストプラクティスの優れた例として、Nüst らによる「[*Ten simple rules for writing Dockerfiles for reproducible data science*](https://doi.org/10.1371/journal.pcbi.1008316)」（英語）[1] を見てみてください。
この論文に関連する [GitHub リポジトリ](https://github.com/nuest/ten-simple-rules-dockerfiles)にも、論文で強調されているルールをどのように適用できるかを示す、[`Dockerfile` の例](https://github.com/nuest/ten-simple-rules-dockerfiles/tree/master/examples)がまとめられています。

<small>[1] Nüst D, Sochat V, Marwick B, Eglen SJ, Head T, et al. (2020) Ten simple rules for writing Dockerfiles for reproducible data science. PLOS Computational Biology 16(11): e1008316. [https://doi.org/10.1371/journal.pcbi.1008316](https://doi.org/10.1371/journal.pcbi.1008316)</small>


::::::::::::::::::::::::::::::::::::::::::::::::::



:::::::::::::::::::::::::::::::::::::::: keypoints

- Docker では、コンテナから Docker ホストのファイルを読み書きできます。
- `Dockerfile` の `COPY` 命令を使うと、Docker ホストのファイルを Docker コンテナイメージに含めることができます。

::::::::::::::::::::::::::::::::::::::::::::::::::


