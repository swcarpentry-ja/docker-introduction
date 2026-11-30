---
title: セットアップ
---

### 作成が必要なウェブサイトのアカウント

次のウェブサイトのアカウントを作成できなかった場合は、レッスンの開始時に助けを求めてください:

- [Docker Hub](https://hub.docker.com)。関連するエピソードで説明するように、Docker Hub は、ビルド済みのコンテナイメージをダウンロードしたり、自分で作成したコンテナイメージをアップロード・ダウンロードしたりするのに使います。

### ダウンロードするファイル

[`docker-intro.zip`](files/docker-intro.zip) ファイルをダウンロードしてください。*このファイルは、[docker-introduction の GitHub リポジトリ](https://github.com/carpentries-incubator/docker-introduction/blob/gh-pages/files/docker-intro.zip)の `files` ディレクトリからダウンロードすることもできます*。

ダウンロードしたファイルをデスクトップに移動して展開してください。`docker-intro` というフォルダに展開されるはずです。

### インストールするソフトウェア

Docker のインストールは着実に簡単になってきていますが、技術的な経験が豊富でないと、自分のコンピュータへの Docker のインストールが一筋縄ではいかない場合もあります。
ワークショップでは、インストール手順を一通り経験したヘルパーを用意するようにしていますが、多少のトラブルシューティングは覚悟しておいてください。

ほとんどの場合、Docker ソフトウェアをインストールするには、コンピュータの管理者権限が必要です。所属組織が管理しているコンピュータを使っていて管理者権限がない場合は、組織の IT スタッフに Docker をインストールしてもらえる*かもしれません*。あるいは、IT サポートスタッフが Docker コマンドを実行できるサーバーへのリモートアクセスを提供してくれる*かもしれません*。

お使いのコンピュータのオペレーティングシステムに応じて、以下の一覧から適切なソフトウェアをインストールしてみてください。これらの手順で Docker をインストールできない場合は、他の選択肢があるかもしれないので、できるだけ早くワークショップの主催者に知らせてください。

:::::::::::::::::::::::::::::::::::::::::  callout

## Docker Desktop のライセンス

Docker Desktop（Windows や macOS にインストールする Docker）は、すべての利用者が無料で使えるわけではありません。
[Docker Desktop のライセンス契約](https://docs.docker.com/subscription/desktop-license/)では、個人利用、教育、非商用のオープンソースプロジェクト、および小規模企業（従業員 250 人未満*かつ*年間売上高 1,000 万米ドル未満）での利用は無料です。
政府機関を含むそれ以外の組織では、有料のサブスクリプションが必要です。
このレッスンを受けるために Docker Desktop を使うことは教育にあたりますが、その後、大規模な組織（多くの大学や研究機関など）で研究やその他の業務に使う場合は、所属組織がライセンスを持っているかどうかを確認してください。

Linux で使われる Docker Engine はオープンソースで、このライセンスの対象ではありません。
[Podman](https://podman.io/) は Windows、macOS、Linux で動作する、無料のオープンソースの代替ツールです。
このレッスンのほとんどの `docker` コマンドは、`docker` を `podman` に置き換えれば動作しますが、出力は少し異なる場合があります。

::::::::::::::::::::::::::::::::::::::::::::::::::

#### Microsoft Windows

**Docker を実行するには管理者権限が必要です！** レッスンの一部は管理者として実行しなくても動作しますが、お使いのマシンで `Run as administrator`（管理者として実行）ができない場合、このワークショップの一部が説明どおりに動作しない可能性があります。

理想的には、[Docker ウェブサイトのドキュメント](https://docs.docker.com/docker-for-windows/install/)に従って Docker Desktop ソフトウェアをインストールできるはずです。Windows 10 Home Edition に Docker Desktop をインストールする手順は、他のバージョンの Windows 10 とは異なることに注意してください。

上記のインストール手順では、Windows 10 システムに Docker をインストールするために必要な最低バージョン（「ビルド」）が示されていることにも注意してください。お使いの Windows 10 のバージョン／ビルドを確認する方法については、[お使いの Windows オペレーティング システムのバージョンを確認する](https://support.microsoft.com/en-us/windows/which-version-of-windows-operating-system-am-i-running-628bec99-476a-2c13-5296-9dd081cdd808)を参照してください。

上記の手順に従って Windows システムに Docker Desktop をインストールできない場合は、非推奨となった Windows 向け Docker である Docker Toolbox の最終リリースを、[Docker Toolbox の GitHub リポジトリのリリースページ](https://github.com/docker/toolbox/releases)からダウンロードできます（Windows インストーラーの `.exe` ファイルをダウンロードしてください）。*この Docker Toolbox の最終リリースには古いバージョンの Docker が含まれているため、本番用途には使わないよう強くお勧めします。ただし、レッスンの内容についていくことはできます。*

:::::::::::::::::::::::::::::::::::::::::  callout

## 警告: Git Bash

Windows で Git Bash をターミナルとして使っている場合、このレッスンの一部のコマンドの実行で問題が起きる可能性があることに注意してください。Git Bash は、コマンドラインで指定したパスを自動的に Windows 形式のパスに書き換えるため、使おうとしている Docker コンテナが混乱してしまいます。例えば、次のコマンドを入力すると:

```
docker run alpine cat /etc/os-release
```

Git Bash は、コマンドを Docker コンテナに渡す前に `/etc/os-release` というパスを `C:\etc\os-release\` に変更してしまい、コンテナはエラーを報告します。Git Bash を使いたい場合は、パスの先頭に `/` をもう一つ追加することで、このパス変換を行わないよう指示できます。つまり、コマンドは次のようになります:

```
docker run alpine cat //etc/os-release
```

これで Git Bash のパス変換機能が抑制されるはずです。


::::::::::::::::::::::::::::::::::::::::::::::::::

#### Apple macOS

理想的には、[Docker ウェブサイトのドキュメント](https://docs.docker.com/docker-for-mac/install/)に従って Docker Desktop ソフトウェアをインストールできるはずです。
現在のバージョンの Docker Desktop ソフトウェアには、macOS バージョン 10.14（Mojave）以降が必要です。

すでに Homebrew や MacPorts でソフトウェアを管理していて、Docker のインストーラーではなくそれらのツールを使いたい場合は、そうすることもできます。Homebrew では、`brew install --cask docker` コマンドを実行します。ただし、初期設定を完了するために Docker のグラフィカルユーザーインターフェースを一度起動する必要があり、その後で Docker のコマンドライン機能が使えるようになることに注意してください。Homebrew でインストールする Docker にも、macOS バージョン 10.14 以降が必要です。
MacPorts の Docker port は、最新のものに加えて古いバージョンのオペレーティングシステムにも対応しているはずですが（[port の詳細](https://ports.macports.org/port/docker/details/)を参照）、MacPorts 経由での Docker のインストール手順は最近テストしていないことに注意してください。

#### Linux

Linux にはあまりにも多くの種類があるため、ここで正確な手順を示すことはできませんが、お使いの Linux ディストリビューションに Docker をインストールするためのドキュメントが見つかることを願っています。すでにインストールされている可能性もあります。まだインストールされていない場合は、[Install Docker Engine](https://docs.docker.com/engine/install/) のページに、サポートされている Linux ディストリビューションの概要と、関連するインストール情報へのリンクがあります。または、以下を参照してください:

- [CentOS への Docker Engine のインストール](https://docs.docker.com/install/linux/docker-ce/centos/)
- [Debian への Docker Engine のインストール](https://docs.docker.com/install/linux/docker-ce/debian/)
- [Fedora への Docker Engine のインストール](https://docs.docker.com/install/linux/docker-ce/fedora/)
- [Ubuntu への Docker Engine のインストール](https://docs.docker.com/install/linux/docker-ce/ubuntu/)

### インストールの確認

Docker のクライアントとサーバーが動作しているかどうかをすばやく確認するには、新しいターミナルまたは ssh セッションで次のコマンドを実行します:

```bash
$ docker version
```

```output
Client:
 Version:           20.10.2
 API version:       1.41
 Go version:        go1.13.8
 Git commit:        20.10.2-0ubuntu2
 Built:             Tue Mar  2 05:52:27 2021
 OS/Arch:           linux/arm64
 Context:           default
 Experimental:      true

Server:
 Engine:
  Version:          20.10.2
  API version:      1.41 (minimum version 1.12)
  Go version:       go1.13.8
  Git commit:       20.10.2-0ubuntu2
  Built:            Tue Mar  2 05:45:16 2021
  OS/Arch:          linux/arm64
  Experimental:     false
 containerd:
  Version:          1.4.4-0ubuntu1
  GitCommit:        
 runc:
  Version:          1.0.0~rc95-0ubuntu1~21.04.1
  GitCommit:        
 docker-init:
  Version:          0.19.0
  GitCommit:        
```

上の出力はインストールが成功した場合のもので、お使いのシステムによって異なります。重要なのは、「Client」と「Server」の両方の部分が動作し、情報を返していることです。インストールの問題をデバッグすることはこの文書の範囲を超えますが、よくあるエラーとしては、ユーザーが `docker` グループに属していないことや、新しいターミナルまたは ssh セッションを開き直し忘れていることが挙げられます。

### レッスンのエピソードからファイルの内容をコピー＆ペーストする方法の簡単な説明

レッスンのウェブサイトからテキストをコピーして、シェルウィンドウの現在の作業ディレクトリにある `myfile` という名前のファイルに貼り付けたいとします。コンピュータのオペレーティングシステムによってさまざまな方法がありますが、私がうまくいった方法は次のとおりです:

- macOS と Linux: `nano` エディタがインストールされている可能性が高く、これを使えばこのようなファイルをとても簡単に作成できます。`nano myfile` を実行し、シェルウィンドウにテキストを貼り付け、<kbd>control</kbd>\+<kbd>x</kbd> を押して終了するだけです。ファイルへの変更を保存するかどうか尋ねられるので、<kbd>y</kbd> を入力して「yes」と答えます。
- `cmd.exe` シェルを実行している Microsoft Windows:
  - `myfile` がすでに存在する場合は、`del myfile` で削除します。
  - `copy con myfile` で、シェルウィンドウに入力した内容が `myfile` にコピーされるようにします。
  - `myfile` に入れたいテキストをシェルウィンドウに貼り付けます。
  - <kbd>control</kbd>\+<kbd>z</kbd> を入力してから <kbd>enter</kbd> を押すと、`myfile` へのコピーが終了し、シェルに戻ります。
  - 念のため、`type myfile` コマンドを実行してファイルの内容を確認できます。
- PowerShell を実行している Microsoft Windows:
  - `cmd.exe` の方法もおそらく使えますが、別の方法として、次の例のように、ファイルの内容をいわゆる「ヒア文字列」として `@'` と `'@` の間に貼り付ける方法もあります（「>」はプロンプトを表します）:
    
    ```
    > @'
    Some hypothetical
    file content that is
    
    split over many
    
    lines.
    '@ | Set-Content myfile -encoding ascii
    ```



<!--  LocalWords:  myfile kbd links.md md endcomment
-->
