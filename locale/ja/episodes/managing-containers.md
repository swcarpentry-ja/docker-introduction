---
title: コンテナの後片付け
teaching: 10
exercises: 0
---

::::::::::::::::::::::::::::::::::::::: objectives

- 実行中のコンテナと完了したコンテナを一覧表示する方法を説明する
- コンテナイメージを一覧表示して削除する方法を知る

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: questions

- 自分のコンピュータ上の Docker コンテナは、どのように操作すればよいですか？
- コンテナやコンテナイメージは、どのように管理すればよいですか？

::::::::::::::::::::::::::::::::::::::::::::::::::

## イメージを削除する

コンテナイメージとそれに対応するコンテナは、ときどき片付けないと、多くのディスク容量を使い始める可能性があります。そのため、使わなくなったコンテナとコンテナイメージは、定期的に削除するのがよいでしょう。

特定のコンテナイメージを削除するには、そのコンテナイメージの詳細、具体的には「Image ID」を調べる必要があります。
例えば、私のノートパソコンに次のコンテナイメージがあったとします:

```bash
$ docker image ls
```

```output
REPOSITORY       TAG         IMAGE ID       CREATED          SIZE
hello-world      latest      fce289e99eb9   15 months ago    1.84kB
```

コンテナイメージは、次のように *Image ID* を指定した `docker image rm` コマンドで削除できます:

```bash
$ docker image rm fce289e99eb9
```

または、次のようにコンテナイメージ名を使うこともできます:

```bash
$ docker image rm hello-world
```

ただし、次のような出力が表示されることがあります:

```output
Error response from daemon: conflict: unable to remove repository reference "hello-world" (must force) - container e7d3b76b00f4 is using its referenced image fce289e99eb9
```

これは、このコンテナイメージをもとに以前実行したコンテナの一部を、Docker がまだ片付けていない場合に起こります。
そのため、コンテナイメージを削除する前に、現在実行中のコンテナや最近実行したコンテナを確認し、それらを削除する方法を知っておく必要があります。

## どのコンテナが実行中か？

コンテナを扱うので、`docker container` コマンドに戻ります。
`docker image` と同様に、次のように入力すると、実行中のコンテナを一覧表示できます:

```bash
$ docker container ls
```

```output
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
```

このコマンドはコンテナを一つも返しませんでした。これは、コンテナがすべて、作業を終えた後に終了し、実行が止まっているためです。

:::::::::::::::::::::::::::::::::::::::::  callout

## `docker ps`

`docker ps` コマンドは `docker container ls` と同じ目的で使われます。これは、実行中のプロセスを表示する Unix シェルコマンドの `ps` に由来しています。


::::::::::::::::::::::::::::::::::::::::::::::::::

## 最近どのコンテナが実行されたか？

実行中のコンテナと、最近完了したコンテナの両方を一覧表示する方法もあります。次のように、`docker container ls` コマンドに `--all`／`-a` フラグを追加します。

```bash
$ docker container ls --all
```

```output
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS                     PORTS               NAMES
9c698655416a        hello-world         "/hello"            2 minutes ago       Exited (0) 2 minutes ago                       zen_dubinsky
6dd822cf6ca9        hello-world         "/hello"            3 minutes ago       Exited (0) 3 minutes ago                       eager_engelbart
```

:::::::::::::::::::::::::::::::::::::::::  callout

## きれいに保つ

Docker がまだ記録しているコンテナの数に驚くかもしれません。
これを防ぐ方法の一つは、`docker container run` に `--rm` フラグを追加することです。
こうすると、コンテナが終了したときに、実行したコンテナの記録が完全に消去されます。
何らかの理由で、実行したコンテナを後から参照する必要がある場合は、このフラグを使わ**ない**でください。


::::::::::::::::::::::::::::::::::::::::::::::::::

## 終了したコンテナを削除するには？

終了したコンテナを削除するには、削除したいコンテナの `CONTAINER ID` を指定して、次のコマンドを実行します。
成功すると、その `CONTAINER ID` が表示されます。

```bash
$ docker container rm 9c698655416a
```

```output
9c698655416a
```

終了したコンテナを削除するもう一つの方法が、`docker container prune` コマンドです。
このコマンドは、終了したコンテナを*すべて*削除するため、オプションとしてコンテナ ID を受け付けないことに注意してください！
コンテナの削除は**永久的**なので、このコマンドの使用には**注意してください**。
**コンテナを一度削除すると、元に戻すことはできません。**
後でもう一度接続したいコンテナがある場合は、このコマンドを使っては**いけません**。
これらのコンテナを削除してよいかどうかの確認が求められます。下の出力を参照してください。
成功すると、削除した各コンテナの `CONTAINER ID` が完全な形で表示されます。

```bash
$ docker container prune
```

```output
WARNING! This will remove all stopped containers.
Are you sure you want to continue? [y/N] y
Deleted Containers:
9c698655416a848278d16bb1352b97e72b7ea85884bff8f106877afe0210acfc
6dd822cf6ca92f3040eaecbd26ad2af63595f30bb7e7a20eacf4554f6ccc9b2b
```

## 今度こそイメージを削除する

実行中の可能性があるコンテナや停止したコンテナをすべて削除したので、もう一度 `hello-world` **コンテナイメージ**の削除を試してみましょう。

```bash
$ docker image rm hello-world
```

```output
Untagged: hello-world:latest
Untagged: hello-world@sha256:5f179596a7335398b805f036f7e8561b6f0e32cd30a32f5e19d17a3cda6cc33d
Deleted: sha256:fce289e99eb9bca977dae136fbe2a82b6b7d4c372474c9235adc1741675f587e
Deleted: sha256:af0b15c8625bb1938f1d7b17081031f649fd14e6b233688eea3c5483994a66a3
```

出力が数行になるのは、あるコンテナイメージが、複数の下位のレイヤーを統合して作られている場合があるためです。
複数の Docker コンテナイメージで使われているレイヤーは、一つだけ保存されます。
これで、`docker image ls` の結果に `hello-world` コンテナイメージは含まれなくなるはずです。



<!--  LocalWords:  keypoints amd64 fce289e99eb9 zen_dubinsky links.md
 -->

<!--  LocalWords:  eager_engelbart endcomment
 -->

:::::::::::::::::::::::::::::::::::::::: keypoints

- `docker container` には、コンテナを操作・管理するためのサブコマンドがあります。
- `docker image` には、コンテナイメージを操作・管理するためのサブコマンドがあります。
- `docker container ls` または `docker ps` で、現在実行中のコンテナに関する情報が得られます。

::::::::::::::::::::::::::::::::::::::::::::::::::
