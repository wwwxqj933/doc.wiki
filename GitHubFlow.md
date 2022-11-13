# Git・Github運用方法

- [GitHub Flow による開発](#github-flow)
- [Issue を作る際の注意点](#issues)
- [Pull Request を作る際の注意点](#prs)
---

<a id="github-flow"></a>
## GitHub Flow による開発

Gitを用いた開発フローは [GitHub Flow](https://guides.github.com/introduction/flow/) で行ないます。

なにか新しい作業を始める場合、以下のような手順で feature/ブランチを作成し作業を行ってください。作業が完了したら `master` へむけて Pull Request をだし、レビューを受けてから `master` へマージするようにしてください。

1. SourceTree でローカルリポジトリのブランチの `master` を選ぶ（チェックアウトする）
2. リモートリポジトリから最新のファイルを Pull してくる
3. SourceTree のブランチボタンをクリックし作業用のブランチをつくる
4. ブランチの名前は `feature/{:id}-test-branch` とする
    - `feature/`は作業ブランチをあらわすディレクトリ名
    - `{:id}` はこの作業に該当するissueの番号を任意に入れてください
    - `test-branch` は作業内容を簡潔にあらわす名称をつけてください
5. 作業を行う
6. 保存のために、適切な粒度で commit する（1つのコミットに全ての更新をまとめない）
    - masterブランチをつくるための最初のコミットは空コミットにする<br>`git commit --allow-empty -m "first commit"`
    - コミットメッセージは `〇〇を修正 #10` などとし Issue 番号を加える
    - サイズの大きいファイルをコミットに含めるかどうかは事前にご確認下さい。
7. きりの良いところでリモート（ github 上）に Push する
8. 作業が終わったら github 上で Pull Request をつくる
9. Pull Request では `feature/{:id}-test-branch`ブランチ を `master`ブランチへマージするように設定をする
11. PR の本文には {:id} 番目の Issue の作業が終了した旨を書く（ Issue 番号を本文に書く）
    - [Pull Request を作成する場合の注意点](#prs) もご参考にしてください
12. 変更点をレビューを依頼する。基本的に **独断でマージしない** で、必ず@jpc-tanakamakotoのレビューをうけてからマージしてください
13. OK の場合はPRを受け付け `master` へとマージする
    - 問題がある場合は 5.〜7. の作業をまた進める

##### 公開手順
  1. 作業ブランチをプッシュ
  2. 作業ブランチを `master` に取り込んでもらうようプルリクエストを送る
  3. レビュワー（@jpc-tanakamakoto）が承認する
  4. Merge Pull Requestボタンを押してマージする
  5. Delete branchを押下し、ブランチを削除
  6. リモートの `master` ブランチからローカルの `master` ブランチへプルする
  7. 完了したIssueと作業ブランチを削除する
  8.  `master` ブランチに切り替えた（チェックアウトした）状態で公開

##### 注意点
※  `master` ブランチは常に本番公開できる状態（最新）にしておく。<br>
※ 納品データを作成する場合も、公開手順6の後に作成すること。<br>
※ ただし、何らかの理由でリモート側でマージできない場合のみ作業ブランチから公開作業を許可します。<br>
※ マージ済みのブランチに追加でコミットはせず、 `master` から新たなブランチ（Issue）を切って下さい。<br>

##### 参考
- [GitHub Flowとは？](https://gist.github.com/Gab-km/3705015)
- [GitHub Flow入門](http://www.atmarkit.co.jp/ait/articles/1401/21/news042.html)
- [GitHub Flow 図解](http://qiita.com/tbpgr/items/4ff76ef35c4ff0ec8314)

---

<a id="issues"></a>
## Issue を作る際の注意点
- Issue は案件ごとに作成してください
- タイトルはIssue の終了条件が分かるものが望ましいです
    - 「〇〇ページの画像を差し替え」
    - 「〇〇ページで起きたバグについて調査し報告」 など
- Issue の本文には何をすれば Issue が終了なのかを明確に記載してください
    - todo ごとにチェックボックスを作ることで全体の進行状況がわかりやすくなります
    - GitHub の Markdown 記法では `- [ ] `という記号でチェックボックスを作ることができます
- Assignees, [Labels](https://github.com/Jpc-ltd/doc/wiki/GitHubLabel), [Milestones](https://github.com/Jpc-ltd/doc/wiki/GitHubMilestone) を適宜設定して投稿してください
- Labelsが初期状態の場合は、[GitHubラベルカラー](https://github.com/Jpc-ltd/doc/wiki/GitHubLabel) を参考に設定して下さい
- Projectsは `JPC` を選択して下さい
- Milestoneは、 [GitHubでのマイルストーンの使い方](https://github.com/Jpc-ltd/doc/wiki/GitHubMilestone) を参考に設定して下さい

#### 参考
- [GitHub Issue の書き方](https://github.com/Jpc-ltd/doc/wiki/GitHubIssue)
- [Markdown の書き方](https://guides.github.com/features/mastering-markdown/)

---

<a id="prs"></a>
## Pull Request を作る際の注意点

Pull requests (PR / プルリク) を作成する際は、変更・追加するページや内容について、なるべく詳細に意図を記述するようにお願いします。合わせて該当ページのURLも記述をお願いします。

Issue とあわせて、PR はなるべく細かく作るようにお願いします。巨大すぎる PR はレビューすることが非常に困難になります。

特に **ページを削除** / **URL を変更** する場合、なぜ削除するのか、その意図を明確にお伝え下さい。

作業中の場合はPRの件名の前に`[WIP]`を付けて下さい。全ての作業が完了し確認できる状態になったら`[WIP]`を削除して再度PRを出して下さい。<br>
PR がマージされ、ブランチが必要なくなった場合は、必ず **ブランチを削除（リモート&ローカル）** するようお願いします。

#### 参考
- [Pull Rquestの書き方](https://github.com/Jpc-ltd/doc/wiki/GitHubPullRequest)

---
<a id="ignore"></a>
## 除外ファイルの設定

[.gitignore_global](https://gist.github.com/jpc-tanakamakoto/22dd96185f5f79eed6088b786d51f908/archive/ce6a79657e23145d793f83dbfd84fb278774ac8b.zip) をホームディレクトリに設置し、各リポジトリごとに下記コマンドを実行。<br>
`git config --global core.excludesfile ~/.gitignore_global`<br>
グローバルで設定すると弊害がある場合は、ローカルに別途 [.gitignore](
https://gist.github.com/jpc-tanakamakoto/3f831df3f7ef7e86343223caa9932541/archive/ce48cbef73fcc70c901413f9e3bb00be289e7e52.zip) を作成して下さい。


---