---
title: Docker コマンドラインの紹介
teaching: 10
exercises: 5
---

::::::::::::::::::::::::::::::::::::::: objectives

- Docker がインストールされ、使える状態になっていることを確認する方法を説明する
- Docker コマンドラインの基本的な操作を実演する
- Docker コマンドの組み込みヘルプを使う

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: questions

- Docker がインストールされて動作しているかどうかは、どうすればわかりますか？
- Docker はどのように操作すればよいですか？

::::::::::::::::::::::::::::::::::::::::::::::::::

## Docker コマンドライン

このセッションのセットアップ手順でインストールした Docker アプリケーションを起動してください。ノートパソコンが Linux の場合や、インストール時に Docker アプリケーションがスタートアップに追加された場合は、この操作は必要ないかもしれません。

:::::::::::::::::::::::::::::::::::::::::  callout

## Docker Hub へのログインが必要になる場合があります

Docker アプリケーションには通常、アプリケーションのメニュー（macOS）またはシステムトレイのアイコン（Windows）から Docker Hub にログインする方法が用意されており、アプリケーションの起動時にログインしておくと便利です。
ログインには、Docker Hub のユーザー名とパスワードが必要です。
Docker Hub が実際に必要になるのはコースの後半ですが、今ログインできるなら、ここでしておいてください。


::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::::  callout

## Docker Hub のユーザー名を確認する

Docker Hub のユーザー名を覚えていない場合（例えば、メールアドレスで Docker Hub にログインしていた場合）は、次の手順で確認できます:

- ウェブブラウザで [https://hub.docker.com/](https://hub.docker.com/) を開く
- メールアドレスとパスワードでサインインする（パスワードは私たちに教えないでください）
- 画面の右上にユーザー名が表示される
  

::::::::::::::::::::::::::::::::::::::::::::::::::

Docker アプリケーションが起動したら、シェル（ターミナル）ウィンドウを開き、次のコマンドを実行して、Docker がインストールされ、コマンドラインツールが正しく動作していることを確認します。以下は Mac 版の出力ですが、具体的なバージョンはあまり気にする必要はありません。以下に示すものと正確に一致する必要はありません。

```bash
$ docker --version
```

```output
Docker version 20.10.5, build 55c4c88
```

上のコマンドは、コンテナを実行する部分の Docker には実際には依存しておらず、Docker がインストールされていて、コマンドラインから正しくアクセスできることだけを確認しています。

Docker が正しく動作していることを確認するコマンドが `docker container ls` コマンドです（このコマンドについては、コースの後半で詳しく説明します）。

詳細な説明は省きますが、インストールしたばかりのシステムでの出力は、おそらく次のようになります:

```bash
$ docker container ls
```

```output
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
```

（`docker system info` コマンドでも Docker が正しくインストールされ、動作していることを確認できますが、出力の量が多くなります。）

しかし、代わりに次のようなメッセージが表示された場合は

```output
Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?
```

Docker Desktop や Docker Engine など、セットアップ手順で用意したものを起動したかどうかを確認する必要があります。

## ヘルプを見る

新しいコマンドラインツールを使うときは、ヘルプを見る必要がよくあります。
こうしたツールには、ツールの使い方を説明するメッセージを表示する、何らかのサブコマンドやフラグ（通常は `help`、`-h`、`--help`）が用意されていることがよくあります。
Docker も同様です。`docker --help` を実行すると、次のような出力が表示されます（`docker` だけを実行してもヘルプメッセージが表示されます）:

```output

Usage:  docker [OPTIONS] COMMAND

A self-sufficient runtime for containers

Options:
      --config string      Location of client config files (default "/Users/vini/.docker")
  -c, --context string     Name of the context to use to connect to the daemon (overrides DOCKER_HOST env var and default context set with "docker context use")
  -D, --debug              Enable debug mode
  -H, --host list          Daemon socket(s) to connect to
  -l, --log-level string   Set the logging level ("debug"|"info"|"warn"|"error"|"fatal") (default "info")
      --tls                Use TLS; implied by --tlsverify
      --tlscacert string   Trust certs signed only by this CA (default "/Users/vini/.docker/ca.pem")
      --tlscert string     Path to TLS certificate file (default "/Users/vini/.docker/cert.pem")
      --tlskey string      Path to TLS key file (default "/Users/vini/.docker/key.pem")
      --tlsverify          Use TLS and verify the remote
  -v, --version            Print version information and quit

Management Commands:
  app*        Docker App (Docker Inc., v0.9.1-beta3)
  builder     Manage builds
  buildx*     Build with BuildKit (Docker Inc., v0.5.1-docker)
  config      Manage Docker configs
  container   Manage containers
  context     Manage contexts
  image       Manage images
  manifest    Manage Docker image manifests and manifest lists
  network     Manage networks
  node        Manage Swarm nodes
  plugin      Manage plugins
  scan*       Docker Scan (Docker Inc., v0.6.0)
  secret      Manage Docker secrets
  service     Manage services
  stack       Manage Docker stacks
  swarm       Manage Swarm
  system      Manage Docker
  trust       Manage trust on Docker images
  volume      Manage volumes

Commands:
  attach      Attach local standard input, output, and error streams to a running container
  build       Build an image from a Dockerfile
  commit      Create a new image from a container's changes
  cp          Copy files/folders between a container and the local filesystem
  create      Create a new container
  diff        Inspect changes to files or directories on a container's filesystem
  events      Get real time events from the server
  exec        Run a command in a running container
  export      Export a container's filesystem as a tar archive
  history     Show the history of an image
  images      List images
  import      Import the contents from a tarball to create a filesystem image
  info        Display system-wide information
  inspect     Return low-level information on Docker objects
  kill        Kill one or more running containers
  load        Load an image from a tar archive or STDIN
  login       Log in to a Docker registry
  logout      Log out from a Docker registry
  logs        Fetch the logs of a container
  pause       Pause all processes within one or more containers
  port        List port mappings or a specific mapping for the container
  ps          List containers
  pull        Pull an image or a repository from a registry
  push        Push an image or a repository to a registry
  rename      Rename a container
  restart     Restart one or more containers
  rm          Remove one or more containers
  rmi         Remove one or more images
  run         Run a command in a new container
  save        Save one or more images to a tar archive (streamed to STDOUT by default)
  search      Search the Docker Hub for images
  start       Start one or more stopped containers
  stats       Display a live stream of container(s) resource usage statistics
  stop        Stop one or more running containers
  tag         Create a tag TARGET_IMAGE that refers to SOURCE_IMAGE
  top         Display the running processes of a container
  unpause     Unpause all processes within one or more containers
  update      Update configuration of one or more containers
  version     Show the Docker version information
  wait        Block until one or more containers stop, then print their exit codes

Run 'docker COMMAND --help' for more information on a command.
```

コマンドの一覧が表示され、ヘルプメッセージの最後には `Run 'docker COMMAND --help' for more information on a command.`（コマンドの詳細は `docker COMMAND --help` を実行してください）と書かれています。
例えば、先ほど実行した `docker container ls` コマンドを見てみましょう。Docker のヘルプから、`container` が Docker のコマンドであることがわかるので、このコマンドのヘルプを見るには、次を実行します:

```bash
docker container --help  # or instead 'docker container'
```

```output

Usage:  docker container COMMAND

Manage containers

Commands:
  attach      Attach local standard input, output, and error streams to a running container
  commit      Create a new image from a container's changes
  cp          Copy files/folders between a container and the local filesystem
  create      Create a new container
  diff        Inspect changes to files or directories on a container's filesystem
  exec        Run a command in a running container
  export      Export a container's filesystem as a tar archive
  inspect     Display detailed information on one or more containers
  kill        Kill one or more running containers
  logs        Fetch the logs of a container
  ls          List containers
  pause       Pause all processes within one or more containers
  port        List port mappings or a specific mapping for the container
  prune       Remove all stopped containers
  rename      Rename a container
  restart     Restart one or more containers
  rm          Remove one or more containers
  run         Run a command in a new container
  start       Start one or more stopped containers
  stats       Display a live stream of container(s) resource usage statistics
  stop        Stop one or more running containers
  top         Display the running processes of a container
  unpause     Unpause all processes within one or more containers
  update      Update configuration of one or more containers
  wait        Block until one or more containers stop, then print their exit codes

Run 'docker container COMMAND --help' for more information on a command.
```

`container ls` コマンドのヘルプもあります:

```bash
docker container ls --help  # this one actually requires the '--help' flag
```

```output
Usage:  docker container ls [OPTIONS]

List containers

Aliases:
  ls, ps, list

Options:
  -a, --all             Show all containers (default shows just running)
  -f, --filter filter   Filter output based on conditions provided
      --format string   Pretty-print containers using a Go template
  -n, --last int        Show n last created containers (includes all states) (default -1)
  -l, --latest          Show the latest created container (includes all states)
      --no-trunc        Don't truncate output
  -q, --quiet           Only display container IDs
  -s, --size            Display total file sizes
```

`docker` コマンドから、たくさんのコマンドが枝分かれしていることに気づいたかもしれません。
考えられるすべてのコマンドとオプションを覚えようとするよりも、コマンドラインから効果的にヘルプを見る方法を身につけるほうがよいでしょう。
いつでもウェブで検索できますが、ツールの組み込みヘルプを見るほうがずっと早く、すぐに答えが見つかることも多いです。
これは Docker だけでなく、コマンドラインベースのほとんどのツールに当てはまります。

:::::::::::::::::::::::::::::::::::::::::  callout

## Docker コマンドラインインターフェース（CLI）の構文

このレッスンでは、[Docker Engine バージョン 1.13 で導入された](https://www.docker.com/blog/whats-new-in-docker-1-13/)最新の Docker CLI 構文を使います。
この新しい構文では、最もよく操作するもの別にコマンドがグループにまとめられています。
上のヘルプの例では、`image` と `container` の管理コマンドが見えますが、これらはそれぞれイメージとコンテナを操作するために使います。
この新しい構文では、`docker [command] [subcommand] [additional options]` というパターンでコマンドを実行します。

上の 2 つのヘルプコマンドの出力を比べると、同じことを複数の方法で実現できることがわかります。
例えば、古い構文で Docker コンテナを起動するには `docker run` を使います。
新しい構文で同じことをするには、代わりに `docker container run` を使います。
古い方法のほうが短く、公式にも引き続きサポートされていますが、新しい構文のほうが意味がわかりやすく、ミスも起こりにくいため、推奨されています。


::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::  challenge

## コマンドを調べる

`docker --help` を実行して、一覧からコマンドを一つ選んでください。
そのコマンドのヘルプを調べましょう。ヘルプの `Usage: ` の部分を見て、そのコマンドがどのように動作するか推測してみてください。

:::::::::::::::  solution

## Solution

`docker image build` コマンドを選んだとします:

```bash
docker image build --help
```

```output
Usage:  docker image build [OPTIONS] PATH | URL | -

Build an image from a Dockerfile

Options:
     --add-host list           Add a custom host-to-IP mapping (host:ip)
     --build-arg list          Set build-time variables
     --cache-from strings      Images to consider as cache sources
     --cgroup-parent string    Optional parent cgroup for the container
     --compress                Compress the build context using gzip
     --cpu-period int          Limit the CPU CFS (Completely Fair Scheduler) period
     --cpu-quota int           Limit the CPU CFS (Completely Fair Scheduler) quota
 -c, --cpu-shares int          CPU shares (relative weight)
     --cpuset-cpus string      CPUs in which to allow execution (0-3, 0,1)
     --cpuset-mems string      MEMs in which to allow execution (0-3, 0,1)
     --disable-content-trust   Skip image verification (default true)
 -f, --file string             Name of the Dockerfile (Default is 'PATH/Dockerfile')
     --force-rm                Always remove intermediate containers
     --iidfile string          Write the image ID to the file
     --isolation string        Container isolation technology
     --label list              Set metadata for an image
 -m, --memory bytes            Memory limit
     --memory-swap bytes       Swap limit equal to memory plus swap: '-1' to enable unlimited swap
     --network string          Set the networking mode for the RUN instructions during build (default "default")
     --no-cache                Do not use cache when building the image
     --pull                    Always attempt to pull a newer version of the image
 -q, --quiet                   Suppress the build output and print image ID on success
     --rm                      Remove intermediate containers after a successful build (default true)
     --security-opt strings    Security options
     --shm-size bytes          Size of /dev/shm
 -t, --tag list                Name and optionally a tag in the 'name:tag' format
     --target string           Set the target build stage to build.
     --ulimit ulimit           Ulimit options (default [])
```

このコマンドは次のように実行できそうだと推測できます:

```bash
docker image build .
```

or

```bash
docker image build https://github.com/docker/rootfs.git
```

ここで `https://github.com/docker/rootfs.git` は、Docker イメージに対応する任意の適切な URL です。



:::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::::



<!--  LocalWords:  keypoints links.md endcomment systray
 -->

:::::::::::::::::::::::::::::::::::::::: keypoints

- ツールバーのアイコンは、Docker が使える状態になっていることを示します（Windows と macOS の場合）。
- 通常、Docker はコマンドラインで操作します。
- 特定の Docker コマンドの実行方法を調べるには、そのコマンドの後ろに `--help` フラグを付けて入力します。

::::::::::::::::::::::::::::::::::::::::::::::::::
