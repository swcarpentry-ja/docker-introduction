---
title: コンテナオーケストレーション
teaching: 10
exercises: 0
questions: 複数のコンテナをデプロイするには、どうすればよいですか？
objectives: コンテナオーケストレーションサービスについて知る
keypoints: Docker Compose、Kubernetes、Docker Swarm は、複数のコンテナをデプロイできるツールです。
---

## コンテナオーケストレーション

複数のコンテナを使う研究ワークフローを手作業で管理することももちろんできますが、複数のコンテナを使うワークフローを管理するときに役立つ、コンテナオーケストレーションツールがいくつかあります。
このレッスンでは、これらのツールの使い方を詳しくは取り上げず、代わりにいくつかの選択肢を簡単に説明し、自分で調べられるよう、これらのツールの使い方に関する有用なリソースを紹介します。

- Docker Compose
- Kubernetes
- Docker Swarm

:::::::::::::::::::::::::::::::::::::::::  callout

## 無法地帯

研究ワークフローでコンテナオーケストレーションツールを使うことは、比較的新しい考え方なので、現時点では、ドキュメントや経験が大量にあるわけではありません。
有用な情報を探して回る必要があるかもしれません。あるいは、もっとよいのは、身近な [RSE](https://society-rse.org/community/rse-groups/)（研究ソフトウェアエンジニア）に連絡して、やりたいことを相談することです。


::::::::::::::::::::::::::::::::::::::::::::::::::

**Docker Compose** は、複数の個別の Docker コンテナからなる、統合されたワークフロー（またはサービス）を構築する方法を提供します。
各コンテナの個別の Dockerfile に加えて、さまざまなコンテナとそれらの連携方法、およびコンテナ間で共有するストレージの定義を記述した、より上位の設定ファイルを用意します。
この上位の設定を定義すれば、一つのコマンドで、オーケストレーションされたコンテナ一式を起動したり停止したりできます。

- [Using Docker Compose for the Simple Deployment of an Integrated Drug Target Screening Platform](https://www.degruyter.com/view/journals/jib/14/2/article-20170016.xml)（英語）
- [Docker Compose Overview](https://docs.docker.com/compose/)（英語）

**Kubernetes** は、Docker Compose と同様の機能を提供する、オープンソースのフレームワークです。
特に優れている点は、プラットフォームに依存せず、さまざまなコンテナ技術と一緒に使えること、そしてクラウドプラットフォームで広く利用できることです。そのため、ワークフローを Kubernetes で実装すれば、必要に応じてさまざまな場所にデプロイできます。
Kubernetes は、コンテナオーケストレーションのデファクトスタンダードになっています。

- [What is Kubernetes](https://kubernetes.io/docs/concepts/overview/what-is-kubernetes/)（英語）

**Docker Swarm** は、似たコンテナを複数コピーしてスケールアウトする方法を提供します。
これにより、研究ワークフローを並列化してスケールアウトし、複数のコピーを実行してスループットを高められる可能性があります。
例えば、ローカルのシステムの複数のコアを活用したり、クラウドでワークフローを実行して、より多くのリソースを利用したりできます。
Docker Swarm は、この分散を実現するために、マネージャーコンテナとワーカーコンテナという考え方を使います。

- [Docker Swarm Overview](https://docs.docker.com/engine/swarm/)（英語）


