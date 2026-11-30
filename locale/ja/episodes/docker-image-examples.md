---
title: コンテナイメージの実践的な使用例
teaching: 10
exercises: 15
---

::::::::::::::::::::::::::::::::::::::: objectives

- 研究プロジェクトで、既存のコンテナイメージと Docker を使う

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: questions

- 自分の仕事に Docker を使うには、どうすればよいですか？

::::::::::::::::::::::::::::::::::::::::::::::::::

Docker コンテナイメージとコンテナを扱う基本を学んだので、学んだことを例となるワークフローに応用してみましょう。
次の例の中から一つ以上を選んで、コンテナを使う練習をしてください。

## GitHub Actions の例

この [GitHub Actions の例](../instructors/e01-github-actions.md)では、クラウドでの継続的インテグレーションについて、また、GitHub でコンテナイメージを使って、コードのテストやウェブサイトのデプロイのような繰り返し作業を自動化する方法について、さらに学べます。

<!--- Placeholder for
## Geospatial Example

Ask @mkuzak to make a PR to add extra for <https://github.com/escience-academy/docker-gdal-demo>

-->

## HPC クラスタでコンテナを使う

大学や国立の計算センターが運用する共有の計算システムでも、コンテナを実行できます。
研究者は、自分のコンピュータでコンテナイメージをビルドしてコンテナをテストし、その後、高性能クラスタやハイスループットグリッドのような共有の計算システムで、本格的な計算作業を実行できます。

落とし穴は何でしょうか？ 大学や国立の計算センターの多くは、Docker コマンドによるコンテナの*実行*をサポートしておらず、代わりに Singularity や Shifter という、よく似たツールを使っています。
ただし、どちらのプログラムも、Docker コンテナイメージをもとにしたコンテナを実行できるため、コンテナイメージを Docker コンテナイメージとして作成し、Docker と Singularity のどちらでも実行できるようにしていることがよくあります。

共有の計算システムで Docker コンテナイメージを使う方法の実際に動く例は、まだありません。これは、システムごとに少しずつ異なるためでもありますが、次のリソースで、どのようになるかを見ることができます:

- [Introduction to Singularity](https://carpentries-incubator.github.io/singularity-introduction/)（英語）: 「Running MPI parallel jobs using Singularity containers」というエピソードを参照してください
- [Container Workflows at Pawsey](https://pawseysc.github.io/container-workflows/)（英語）: 「Run containers on HPC with Shifter (and Singularity)」というエピソードを参照してください

## 例を募集しています

自分の分野に関連するワークフローで Docker を使った、別の例はありますか？ このエピソードやレッスンの追加資料のセクションに追加できるよう、[issue を作成する](https://github.com/swcarpentry-ja/docker-introduction/issues/new)か、[プルリクエストを送って](https://github.com/swcarpentry-ja/docker-introduction/pulls)ください。






:::::::::::::::::::::::::::::::::::::::: keypoints

- 研究プロジェクトで Docker と既存のコンテナイメージを使う方法は、たくさんあります。

::::::::::::::::::::::::::::::::::::::::::::::::::
