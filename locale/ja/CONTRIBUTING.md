## コントリビューション

[The Carpentries][cp-site]（[Software Carpentry][swc-site]、[Data Carpentry][dc-site]、[Library Carpentry][lc-site]）はオープンソースプロジェクトであり、あらゆる種類の貢献を歓迎します。
新しいレッスン、既存の教材の修正、バグ報告、提案された変更のレビューなど、すべて歓迎です。

### 貢献者の同意事項

貢献することにより、あなたの作品を[私たちのライセンス](LICENSE.md)のもとで再配布することに同意したものとみなされます。
その代わりに、私たちは、あなたの issue や変更の提案に、できるだけ速やかに対応し、あなたがコミュニティの一員になれるよう手助けします。
[The Carpentries][cp-site] に関わるすべての人は、[行動規範](CODE_OF_CONDUCT.md)に従うことに同意しています。

### 貢献の方法

始めるのに最も簡単な方法は、スペルミス、不自然な表現、事実の誤りについて、issue を作成して知らせることです。
これは、自己紹介をして、コミュニティのメンバーと出会うのによい方法です。

1. [GitHub][github] のアカウントを持っていない場合は、[メールでコメントを送る][contact]ことができます。
   ただし、以下の他の方法を使っていただくほうが、より早く対応できます。

2. [GitHub][github] のアカウントを持っている、または[作成][github-join]してもよいが、Git の使い方はわからない場合は、[issue を作成して][repo-issues]、問題を報告したり、改善を提案したりできます。
   これにより、その項目を誰かに割り当て、スレッド形式の議論で対応できます。

3. Git に慣れていて、教材を追加したり変更したりしたい場合は、プルリクエスト（PR）を送ることができます。
   その手順は[以下に記載しています](#using-github)。
   必要な変更のヒントとしては、Carpentries 全体の[未解決の issue の一覧][issues]を見てみてください。

注: ウェブサイトをローカルでビルドしたい場合は、[Workbench のドキュメント][template-doc]を参照してください。

### 貢献する場所

1. このレッスンを変更したい場合は、ここに issue やプルリクエストを追加してください。
2. ワークショップのウェブサイトで使われているテンプレートを変更したい場合は、[Workbench のドキュメント][template-doc]を参照してください。


### 貢献する内容

貢献の方法はたくさんあります。新しい演習を書くことや、既存の演習を改善することから、ドキュメントを更新したり補ったりすること、動作しないもの、わかりにくいもの、足りないものについて[バグ報告][issues]を送ることまで、さまざまです。
アイデアを探している場合は、[このリポジトリの issue の一覧][repo-issues]や、[Data Carpentry][dc-issues]、[Library Carpentry][lc-issues]、[Software Carpentry][swc-issues] のプロジェクトの issue を見てください。

issue へのコメントやプルリクエストのレビューも同じように歓迎します。私たちは、一人でいるときより、一緒にいるときのほうが賢いのです。
**初心者や新しく参加した人からのレビューは、特に価値があります**。このレッスンをしばらく使っている人は、教材の一部がどれほどわかりにくいかを忘れてしまいがちなので、新鮮な目はいつでも歓迎されます。

### 貢献*してほしくない*内容

私たちのレッスンには、一般的なワークショップで扱いきれる量よりも多くの教材がすでに含まれているため、通常は、追加する概念やツールを*求めていません*。
原則として、新しいアイデアを取り入れたい場合は、(a) それを教えるのにかかる時間を見積もり、(b) そのための余地を作るために何を削るかを説明する必要があります。
前者は、貢献者が必要な条件について正直になることを、後者は、優先順位をよく考えることを促します。

また、一つのプラットフォームでしか動作しない演習やその他の教材も求めていません。
私たちのワークショップには、通常、Windows、macOS、Linux のユーザーが混在しています。使えるものであるためには、レッスンがこの 3 つすべてで同じようにうまく動作する必要があります。

### GitHub を使う

GitHub を通じて貢献する場合は、[How to Contribute to an Open Source Project on GitHub][how-contribute]（英語）を見ておくとよいでしょう。
簡単に言うと、変更の管理には [GitHub flow][github-flow] を使います:

1. 大きな変更ごとに、手元にあるこのリポジトリのコピーで新しいブランチを作成する。
2. そのブランチで変更をコミットする。
3. そのブランチを、GitHub 上のこのリポジトリのフォークにプッシュする。
4. そのブランチから、[上流のリポジトリ][repo]にプルリクエストを送る。
5. フィードバックを受け取ったら、手元で変更を加えて、GitHub 上のブランチにプッシュする。プルリクエストは自動的に更新される。

注: 公開されているレッスンのコピーは、通常 `main` ブランチにあります。

各レッスンには、issue やプルリクエストをレビューする、あるいは他の人にレビューを促すメンテナーのチームがいます。
メンテナーはコミュニティのボランティアで、レッスンに何をマージするかについて、最終的な決定権を持っています。

### その他のリソース

The Carpentries は、世界中にボランティアと学習者がいる国際的な組織です。
私たちは、包括性という価値観と、知識の共有、教育、学習への情熱を共有しています。
ソーシャルメディア、Slack、ニュースレター、メーリングリストなど、The Carpentries のコミュニティとつながる方法が、<https://carpentries.org/connect/> に複数掲載されています。
[メールで連絡する][contact]こともできます。

[repo]: https://example.com/FIXME
[repo-issues]: https://example.com/FIXME/issues
[contact]: mailto:team@carpentries.org
[cp-site]: https://carpentries.org/
[dc-issues]: https://github.com/issues?q=user%3Adatacarpentry
[dc-lessons]: https://datacarpentry.org/lessons/
[dc-site]: https://datacarpentry.org/
[discuss-list]: https://carpentries.topicbox.com/groups/discuss
[github]: https://github.com
[github-flow]: https://guides.github.com/introduction/flow/
[github-join]: https://github.com/join
[how-contribute]: https://egghead.io/courses/how-to-contribute-to-an-open-source-project-on-github
[issues]: https://carpentries.org/help-wanted-issues/
[lc-issues]: https://github.com/issues?q=user%3ALibraryCarpentry
[swc-issues]: https://github.com/issues?q=user%3Aswcarpentry
[swc-lessons]: https://software-carpentry.org/lessons/
[swc-site]: https://software-carpentry.org/
[lc-site]: https://librarycarpentry.org/
[template-doc]: https://carpentries.github.io/workbench/
